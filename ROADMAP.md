# Find an agent workspace after a failed lookup

Someone returning to several workspaces needs to decide whether to repair
the checkout or create a workspace. Empty output alone cannot tell them.

## v0.1.0

`jj_agent_list` passes through the original error and status when
`jj workspace list` fails. A successful empty query still reports no
workspaces. The picker, diff, done and prune commands also stop on query
failure. Test a missing binary, a failed query, an empty result and
a normal table, including piped output.

## Next

Extend the workspace picker tests to cover cancellation
separately from a failed listing. In both cases the working directory and
command line should remain untouched.
