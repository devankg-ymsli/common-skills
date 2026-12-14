# ADR Writer

Writes Architecture Decision Records in the team's template, numbered and filed next to your existing ADRs.

## What it does

- Finds your ADR folder (`docs/adr/`, `docs/decisions/` and similar) and reads the latest ADRs to match their style.
- Works out the next number and file name, such as `0012-use-postgres-for-job-queue.md`.
- Asks for whatever is missing in one short list: the decision, the problem, the options considered, why the chosen one won, who decided and when.
- Fills in `templates/adr.md`: Context, Decision, Options considered, Consequences (good and bad), and Revisit when.
- Marks a superseded ADR as `Superseded by ADR-NNNN` and updates the ADR index if there is one.

It does not make up options, numbers or benchmarks. If you have not compared alternatives, it tells you the record will be weak and helps you list some.

## When to use it

- Right after a design discussion, while the reasons are fresh.
- When a PR introduces a new database, queue, framework or cloud service.
- When someone asks "why do we do it this way?" and the answer is not written down.

## Compatibility

Works in Claude Code, Cursor and Windsurf. No configuration needed. To use your own template, replace `templates/adr.md` in your local copy; keep the headings stable so older ADRs stay consistent.

## Example

Ask: "Write an ADR: we're moving background jobs from Redis lists to Postgres with SKIP LOCKED, because we keep losing jobs on Redis failover and we already run Postgres. We also looked at Azure Service Bus."

The skill creates `docs/adr/0012-use-postgres-for-job-queue.md` with:

- **Status:** Proposed
- **Context:** jobs lost during Redis failovers, two incidents this quarter, Postgres already operated by the team
- **Decision:** "We will store background jobs in a Postgres table and claim them with `SELECT ... FOR UPDATE SKIP LOCKED`."
- **Options considered:** Postgres (chosen), Azure Service Bus, keep Redis with AOF persistence
- **Consequences:** fewer moving parts and transactional enqueue; more load on the primary database; throughput ceiling to monitor
- **Revisit when:** sustained queue throughput passes the agreed limit

Then it suggests opening a PR so the decision is reviewed.

## Notes

- Accepted ADRs are not rewritten. A change of mind gets a new ADR that supersedes the old one.

Owner: Rahul Verma (Platform)
