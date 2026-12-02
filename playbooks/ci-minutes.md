# Keep CI within its minutes

Use when adding or changing a workflow trigger, schedule or matrix in a private
repository.

Hosted-runner minutes for private repositories come from one allowance per
account. When the allowance is used up and no further spending is permitted,
every private workflow of the account stops, including the scans the
[repository security baseline](../SECURITY_BASELINE.md) requires, and changes
merged in the meantime carry no checks. Standard hosted runners are free for
public repositories.

## Estimate before adding

Estimate the monthly minutes a change adds: runs per month multiplied by the
billed minutes of one run. The host bills each job rounded up to a whole minute,
so a run costs the sum over its jobs, not its wall-clock time.

- A matrix with one job per item costs at least one minute per item and run.
  Process the items in one job unless they need separate runners or isolation.
- Every trigger runs the workflow again for the same change. A workflow on
  `push` and `pull_request` without branch filters runs twice for each commit
  to a pull request branch, and each manual dispatch adds a run.
- A schedule more frequent than daily states its reason next to the schedule
  definition.
- Work whose code and output can be public runs in a public repository.

## Make exhaustion visible

Configure usage alerts on the account below the allowance, for example at 75 %
and 90 %. The alert is the check; the estimate above informs the design but
does not enforce anything.
