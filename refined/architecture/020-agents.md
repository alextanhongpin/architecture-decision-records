# ADR architecture-020: Agent (Actor) Pattern for Tool-Driven Automation

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR architecture-019](019-reusable-architecture.md), [ADR architecture-001](001-step-driven-development.md), [ADR architecture-018](018-metapatterns.md)

## Context

Some workloads are not request/response business operations but **automation**: crawling and
scraping websites, driving a browser (Playwright), migrating data between systems, running
LLM-assisted tasks. Structuring these with clean-architecture layers produces code shaped around how
we talk to infrastructure (browser sessions, DB handles) rather than around the task, and the
infrastructure handles leak everywhere.

## Decision

For tool-driven automation we structure code as **agents** (a synonym for *actors*) that use
**tools** inside a **workspace**:

- **Tool** — a narrow interface to one capability: `Browser`, `DB`, `HTTPFetcher`, `FileStore`,
  `LLM`. Tools hide infrastructure details.
- **Agent** — receives a *command* (task input), uses only the tools it was given, and returns a
  *report* (structured result: outcome, data, errors, metrics). Agents hold no global state.
- **Workspace** — the environment an agent runs in: the set of tools, configuration, deadlines and
  a scratch area. It owns resource lifecycles (open/close browser, transactions).

### Rules

1. **Agents MAY be nested.** An agent that needs an additional capability delegates to a sub-agent
   that owns that tool (e.g. `CrawlAgent` opens a browser and delegates page work to a
   `BrowserAgent`). Each sub-agent returns a report to its parent.
2. **Commands and reports are typed structs**, serializable so runs can be logged, replayed and
   tested with snapshots.
3. **Tools are injected** through the workspace, defined as interfaces by the agent that consumes
   them (same principle as gateways in [ADR architecture-019](019-reusable-architecture.md)).
4. **Every agent run has a context deadline**, and tools respect cancellation.
5. **Long or scheduled runs execute as background jobs** ([ADR architecture-003](003-background-job.md))
   with idempotent commands.
6. **Scope.** The pattern is for automation and integration workloads; ordinary business features
   keep the CAGE layout. Inside an agent, logic is still written as steps
   ([ADR architecture-001](001-step-driven-development.md)).

### Example

```go
type CrawlCommand struct {
	StartURL string
	MaxPages int
}

type CrawlReport struct {
	Pages  []PageResult
	Errors []string
}

type Browser interface {
	Open(ctx context.Context) (Page, error)
	Close() error
}

type CrawlAgent struct {
	browser Browser // tool from the workspace
}

func (a *CrawlAgent) Run(ctx context.Context, cmd CrawlCommand) (CrawlReport, error) {
	page, err := a.browser.Open(ctx)
	if err != nil {
		return CrawlReport{}, fmt.Errorf("open browser: %w", err)
	}
	defer a.browser.Close()

	pageAgent := &PageAgent{page: page} // nested agent owning the page tool
	var report CrawlReport
	queue := []string{cmd.StartURL}
	for len(queue) > 0 && len(report.Pages) < cmd.MaxPages {
		url := queue[0]
		queue = queue[1:]
		res, err := pageAgent.Run(ctx, VisitCommand{URL: url})
		if err != nil {
			report.Errors = append(report.Errors, fmt.Sprintf("%s: %v", url, err))
			continue
		}
		report.Pages = append(report.Pages, res.Page)
		queue = append(queue, res.Links...)
	}
	return report, nil
}
```

## Consequences

### Positive

- Code reads as "who does what with which tools"; infrastructure is behind narrow tool interfaces.
- Agents are testable with fake tools; reports are easy to snapshot and audit.
- Natural fit for composition (nested agents) and for LLM-driven tool use.

### Negative / Trade-offs

- A second structural pattern next to CAGE; teams must know when to use which.
- Deep nesting can obscure control flow; keep hierarchies shallow.

## Alternatives Considered

- **Clean-architecture layers for automation scripts** — structure follows infrastructure, not the
  task.
- **Unstructured scripts** — fast to start, unmaintainable and untestable beyond a single use.
