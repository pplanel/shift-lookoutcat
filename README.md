# shift-lookoutcat

Watches the GCE runners of Pedro's repos from GitHub's own runners, every 5
minutes: a job stuck waiting for a VM that is gone gets a new one, an idle VM is
deleted, an offline runner with no VM is unregistered. The runners themselves
are launched by pplanel/shift-ops.

Public, so its minutes are free. Its runs log counts only, never names.

Needs, in this repo: the `RUNNER_APP_ID` variable and the `RUNNER_APP_KEY`
secret (the runner App, installed on every watched repo), and the Workload
Identity provider in shift-ops accepting this repo.

^..^
 +
