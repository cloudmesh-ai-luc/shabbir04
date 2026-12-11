# Status

## cloudmesh-ai-vm

* due Thus Nov 19/26: 
    * What concrete progress did you make in your local cloud
       * include urls to pull requests and/or issues
    * What progress have you made in chameleon and/or jetstream
       * include urls to pull requests and/or issues
     * What progress have you made in your public cloud such as aws, azure, gcp
        * include urls to pull requests and/or issues
* due Thus Dec 03: 
    * What concrete progress did you make in your local cloud
       * include urls to pull requests and/or issues
        * include the link to your smoke test results in cloudmesh-ai-vm-results
    * What progress have you made in chameleon and/or jetstream
        * include urls to pull requests and/or issues
        * include the link to your smoke test results in cloudmesh-ai-vm-results
     * What progress have you made in your public cloud such as aws, azure, gcp
        * include urls to pull requests and/or issues
        * include the link to your smoke test results in cloudmesh-ai-vm-results
* due Thus Dec 10: 
    * What concrete progress did you make in your local cloud
       * include urls to pull requests and/or issues
        * include the link to your smoke test results in cloudmesh-ai-vm-results
    * What progress have you made in chameleon and/or jetstream
        * include urls to pull requests and/or issues
        * include the link to your smoke test results in cloudmesh-ai-vm-results
     * What progress have you made in your public cloud such as aws, azure, gcp
        * include urls to pull requests and/or issues
        * include the link to your smoke test results in cloudmesh-ai-vm-results

## Keeping up with Piazza (@194)

* The class statistics showed **99 viewed posts**, below 140. Most posts had still been read: every new post arrives as an email notification in Outlook with the full text, but Piazza only counts posts that are opened on the website.
* On Nov 19 the remaining posts were opened on the web interface: **173 viewed**, 7 unread.
* From now on, as @191 asks: read Piazza on the web interface every day before working on `cmx` or the project, and receive notifications for follow-ups and replies too, not only new posts.

## Week of Dec 10, 2026

* **New branch `dev4` (Dec 7):** the professor moved development to `dev4` and reviewed the open `dev3` pull requests (labels `dev3:` and `NO SMOKE TEST`). I checked mine against `dev4`: all three bugs are still there, and the branches conflict with `dev4`, so each fix is redone on a branch from `dev4`. The `dev4` work is in a separate checkout (`git worktree` with its own virtual environment), so my project keeps using `dev3`.
* **Professor's note ([@259](https://piazza.com/class/mt5rkdsycb31c3/post/259), Dec 8):** no more ports of `dev3` fixes; get `tests/smoke/cli2` working first (valid for the whole class). My next `cmx` work is therefore cli2 on AWS (see "Public cloud: AWS").
* **Smoke test results (Dec 7):** [Jetstream on `dev4`](https://github.com/cloudmesh-ai/cloudmesh-ai-vm-results/blob/main/khajashabbirahmed/smoke/jetstream-cli-khajashabbirahmed-dev4-fix-jetstream-smoke-2026-12-07--22-06.txt) (passed, all 14 steps), [Multipass on `dev4`](https://github.com/cloudmesh-ai/cloudmesh-ai-vm-results/blob/main/khajashabbirahmed/smoke/multipass-cli-khajashabbirahmed-upstream-dev4-2026-12-07--22-15.txt) (passed, all 8 steps) and [AWS on `dev4`](https://github.com/cloudmesh-ai/cloudmesh-ai-vm-results/blob/main/khajashabbirahmed/smoke/aws-cli-khajashabbirahmed-dev4-aws-cli2-smoke-2026-12-07--22-52.txt) (passed: 6 steps passed, 3 skipped).

### Local cloud: Multipass

* **Project on `dev3` (`217cd93`, Dec 7):** checked again after the `dev3` changes of Dec 2: `make deploy CLOUD=multipass` 183 s, `make start` HTTPS after 32 s, `make demo` works (without a login: HTTP 401), `make destroy` deleted the VM. The same times as on Nov 26.
* **Smoke test results:** [Multipass on `dev4` (`062aa13`), Dec 7](https://github.com/cloudmesh-ai/cloudmesh-ai-vm-results/blob/main/khajashabbirahmed/smoke/multipass-cli-khajashabbirahmed-upstream-dev4-2026-12-07--22-15.txt): passed, all 8 steps (start 122 s with the image download, stop 3.7 s, delete 0.1 s). `tests/smoke/multipass/test-cli.py` ran unchanged on `dev4` (with `--noconftest`, for the reasons in #217).

### OpenStack: Jetstream and Chameleon

* **[PR #216](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/216) (`dev4`):** port of [PR #194](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/194) (`cmx vm run`, the SSH wait in `cmx vm start` and the printed hints use the private key, [#131](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/issues/131)), as the review of #194 suggested ([comment on #194](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/194#issuecomment-7505418952)). Tested live on Jetstream with the ssh-agent switched off: on `dev4`, `cmx vm run` fails with `Permission denied (publickey)` and the SSH wait times out; with the fix both work. Unit tests: 287 passed, 1 failed; the same test fails on `dev4` without the change.
* **[PR #217](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/217) (`dev4`):** the Jetstream CLI smoke test could not run on `dev4`. `conftest.py` stopped every smoke test when `clouds.yaml` has no `chameleon.username`; the regex for the new VM's name never matched, so the test stopped after `start` and left the VM running; and the key upload used `id_ed25519.pub.pub` and a different name than the one the test deletes. With the fix the test passes (results above).
* **Reported in #217 for the professor to decide:** the shared smoke cleanup deletes every VM named `test-*` or `*smoke-*` on all providers, and the Jetstream and Chameleon projects are shared by the class; the smoke tests print the whole `clouds.yaml`, including credentials; the `ssh_key` fixture requires `~/.ssh/id_rsa` and an ssh-agent; step 2 changes `default_cloud` in the real `clouds.yaml`.
* **[PR #195](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/195) (floating IP):** the review says the fix is still missing on `dev4`, but floating IPs should be kept for now. On `dev4`, `cmx vm start` reuses an unassigned floating IP first, so I [asked](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/195#issuecomment-7505429858) whether the port should keep the IP on `cmx vm delete` and fix only `cmx vm ip release`.
* **Chameleon:** no run this week.
* **Closed by the professor as "merged" (Dec 8):** [PR #216](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/216) (private key for `cmx vm run`) and [PR #217](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/217) (Jetstream CLI smoke test). On Dec 10 their changes were not yet on `dev4` or any other branch of cloudmesh-ai-vm (the newest `dev4` commit is [`5a752bb`](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/commit/5a752bb114256379cadd0b48adaba196bf2c0e34), #218), so this is still to be checked.

### Public cloud: AWS

* **[PR #218](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/218) (`dev4`):** port of [PR #196](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/196) (on AWS, `cmx vm key list`, `upload` and `delete` looked for methods libcloud does not have, so they always said "not supported"). The review of #196 asked whether kbass-maker's changes to the AWS, Azure and Google providers are in `dev4` yet. They are (#166, #168, #173, #176, #178, #179), and none of them change the key-pair code ([comment on #196](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/196#issuecomment-7505805237)). Tested live on AWS on `dev4`: without the fix, `cmx vm key list` says "does not support the feature: get_keys"; with it, listing, uploading and deleting a test key pair work. Unit tests: 289 passed, 1 failed; the same test fails on `dev4` without the change.
* **[PR #219](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/219) (`dev4`):** `tests/smoke` had no AWS test, so I added AWS to the professor's `cli2` smoke test, as its README describes for new providers. The AMI, instance type, region, key pair and access keys come from my `clouds.yaml`, never from the repository. The first runs on AWS found four bugs, which this PR also fixes: `cmx vm list` showed one row of `None` (wrong key names); `cmx vm start` printed the instance ID instead of the name; `start` returned before the instance was running, so `cmx vm stop` failed; and deleted instances stayed in the list for about an hour. Unit tests: 10 new, 289 passed, 1 failed (the same test fails on `dev4` without the change).
* **Smoke test results:** [AWS on `dev4` (`d6b86ad`), Dec 7](https://github.com/cloudmesh-ai/cloudmesh-ai-vm-results/blob/main/khajashabbirahmed/smoke/aws-cli-khajashabbirahmed-dev4-aws-cli2-smoke-2026-12-07--22-52.txt): passed, 6 steps passed and 3 skipped in 26 s (start 7.6 s, stop 0.7 s, delete 0.7 s, `t4g.small` in us-east-2). Skipped: the key upload, which #218 fixes (with #218 the step passes on AWS); the security group, which is also "not supported" on AWS; and shelve, which EC2 does not have. The VM was deleted at the end.
* **Reported in #219:** a `libcloud/` stub package at the repository root is imported instead of the real apache-libcloud whenever Python runs from the repository root (`python -m pytest`, `PYTHONPATH=.`), so AWS, Azure and Google get a dummy driver that never contacts the cloud. In my first AWS run, the image step passed in 0.01 s without contacting AWS. The unit tests give the same result without the stub.
* **Applied by the professor (Dec 8):** #218 fully, by hand in [`5a752bb`](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/commit/5a752bb114256379cadd0b48adaba196bf2c0e34) with its unit tests. #219 only partly ("applied by hand" because it conflicted): the shared libcloud fixes are in `dev4` (`cmx vm list` shows the VMs instead of `None`, deleted VMs are hidden); the AWS changes are not (`start` waits until the instance is running and returns the name, the filter for instances that are shutting down, AWS in cli2, the README section and the 10 unit tests).
* **cli2 on AWS, still to do:** since [`503b693`](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/commit/503b6931e30052339b522a9c51f8641c2de696a0) cli2 tests only the `default_cloud` from `clouds.yaml`, and only if it is in `PROVIDER_DEFAULTS`. `aws` is not there, so cli2 silently tests Multipass instead. Without the missing `start` changes, `cmx vm stop` right after `start` fails on AWS, and `dev4` now saves the instance ID as the last VM. Next (after the Dec 10 presentation): one small `dev4` PR with only these changes, and a new cli2 run on AWS.

### Project (InferScale)

* **Report location ([@132](https://piazza.com/class/mt5rkdsycb31c3/post/132)):** moved the report to [`project/project.md`](../project/project.md), with `project/images/` and the slides in `project/presentation/`. `docs/project` is a link to `../project`, so the [website](https://cloudmesh-ai-luc.github.io/shabbir04/project/project/) still shows the same report. CI and the website build passed.
* **LLMs used ([@255](https://piazza.com/class/mt5rkdsycb31c3/post/255)):** added section [12. LLMs Used](../project/project.md#12-llms-used) (Claude Code, and Gemma 4 31B on Jetstream for the Oct 29 review) and my two rows to the [@226](https://piazza.com/class/mt5rkdsycb31c3/post/226) table (Claude Code with the Claude Pro plan, $20/month; Gemma 4 31B, free via Jetstream).
* **Final presentation ([@252](https://piazza.com/class/mt5rkdsycb31c3/post/252)):** signed up for Thu Dec 10, 5:15–5:30 PM CST (6:15 PM EST), with working links to `project.md`, the docs, the code and the repository.
* **`make view` ([`cbe5c36`](https://github.com/cloudmesh-ai-luc/shabbir04/commit/cbe5c36)):** one command opens the three web interfaces in the browser: the InferScale web page of every deployed cloud, the Grafana dashboard and the Prometheus alerts.
* **AWS check before the presentation (Dec 8):** `make deploy` 6 min, `make start` 53 s, `make monitor` 34 s, `make demo` as before, `make load` (5 users, 60 s) 263 requests with 0 failures (p50 120 ms, p95 180 ms), Prometheus showed AWS as `up` with no alert, and `make view` opened all three pages. `make destroy` deleted the VM; no instance and no Elastic IP were left.
* **Fix found by the check ([`ef0a62c`](https://github.com/cloudmesh-ai-luc/shabbir04/commit/ef0a62c)):** the AWS security group allowed SSH and HTTPS only from my IP of Nov 27, and my public IP had changed, so `make deploy` would have failed at SSH (and would again on campus). `deploy.sh` now moves the rules for ports 22 and 443 to my current IP before every step on AWS; [report section 11](../project/project.md#11-issues).
* **Final presentation (Dec 10):** given in class, with a 2-minute [demo video](../project/video/inferscale-demo.mp4): the web page on all three clouds, `make demo`, Grafana, a load test, failover (200 of 200 answered) and the `CloudDown` alert. All clouds were torn down before the talk (no instance or IP left on AWS or Jetstream).
* **Report matches the code (Dec 10):** the architecture diagram in [section 5.1](../project/project.md#51-architecture) and sections 2, 5.3, 5.4, 5.7 and 7 showed a container registry that the project never used; they now say what the code does: each VM clones the repository and builds its own images.
* **Last two targets of section 9 (Dec 10):** on a new Multipass deployment, `/api/filter` was right for 18 of 20 hand-labeled reviews (target 18), and the history kept all 5 analyses after all three containers were removed and created again ([results](../project/project.md#results-nov-27)).

## Week of Dec 3, 2026

* **Smoke test results:** [`khajashabbirahmed/smoke`](https://github.com/cloudmesh-ai/cloudmesh-ai-vm-results/tree/main/khajashabbirahmed/smoke) in `cloudmesh-ai-vm-results` (8 files: Multipass and Jetstream, Nov 5 and Nov 19).
* **Git identity ([@241](https://piazza.com/class/mt5rkdsycb31c3/post/241)):** `user.name` and `user.email` set to my full name and LUC email on my Mac; all repos in `~/work` use them.

### Local cloud: Multipass

* **Smoke test results:** [Nov 5](https://github.com/cloudmesh-ai/cloudmesh-ai-vm-results/blob/main/khajashabbirahmed/smoke/multipass-cli-khajashabbirahmed-2026-11-05--16-34.txt) (passed, 33 s) and [Nov 19](https://github.com/cloudmesh-ai/cloudmesh-ai-vm-results/blob/main/khajashabbirahmed/smoke/multipass-cli-khajashabbirahmed-2026-11-19--01-04.txt) (passed, 45 s).
* **`cmx vm start <name>` resumes a stopped VM again ([#144](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/issues/144)):** my fix from [PR #145](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/145) was merged on Nov 19 through [PR #147](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/147), which kbass-maker opened with Lima and Multipass lifecycle tests after the review asked for Lima to be tested.
* **Project (Nov 26):** `make deploy CLOUD=multipass` creates the VM with `cmx vm` and runs all three containers: deploy 3 min, HTTPS answering after 32 s; `make destroy` deleted the VM.

### OpenStack: Jetstream and Chameleon

* **Smoke test results (Jetstream):** [Nov 5](https://github.com/cloudmesh-ai/cloudmesh-ai-vm-results/blob/main/khajashabbirahmed/smoke/jetstream-cli-khajashabbirahmed-2026-11-05--16-42.txt) (failed: `cmx vm list` shortened long VM names) and [Nov 19](https://github.com/cloudmesh-ai/cloudmesh-ai-vm-results/blob/main/khajashabbirahmed/smoke/jetstream-cli-khajashabbirahmed-2026-11-19--01-11.txt) (1 failed, 1 passed).
* **Merged Nov 19:** [PR #141](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/141) full VM names in `cmx vm list` ([#140](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/issues/140), the Nov 5 failure) and [PR #143](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/143) floating IP shown in `cmx vm list` ([#142](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/issues/142)).
* **Opened Dec 3:** [PR #194](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/194) `cmx vm run`, the SSH wait in `start` and the printed hints use the private key (follow-up to [#131](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/issues/131)); [PR #195](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/195) `cmx vm delete` and `cmx vm ip release` release the floating IP instead of leaving it allocated.
* **Test IPs:** [PR #148](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/148) and [PR #163](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/163) (no real IPs in the `list()` tests) were closed; the professor added synthetic test IPs himself ([`9bcd518`](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/commit/9bcd518)).
* **Chameleon:** no new smoke result. KVM@TACC answered `No valid host was found`, and `cmx` left the ERROR VM and its lease behind; reproduction and a rollback algorithm on [#125](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/issues/125#issuecomment-7004189242) (now assigned to kbass-maker). The project uses Jetstream instead (decided Nov 26).
* **Project on Jetstream (Nov 26):** `make deploy CLOUD=jetstream` (`m3.tiny`, floating IP) 3 min, HTTPS after 43 s, about 180 ms per prediction from my Mac; `make destroy` deleted the VM and released the floating IP.

### Public cloud: AWS

* **Opened Dec 3:** [PR #196](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/196) `cmx vm key list/upload/delete` on AWS use libcloud's key-pair API.
* **Project on AWS (Nov 26):** `cmx vm start --noip` made a `t4g.small` VM in `us-east-2`; `make deploy CLOUD=aws` 4 min, HTTPS after 37 s, about 200 ms per prediction; `make destroy` left no instance, disk or Elastic IP; cost $0.00 (Free plan).
* **Smoke test results:** none yet, because `tests/smoke` has no AWS test. Next: write `test-aws-cli.py` based on `test-jetstream-cli.py` and add its results by Dec 10.

## Week of Nov 19, 2026

* **Proficiency check ([@218](https://piazza.com/class/mt5rkdsycb31c3/post/218), private):** screen recording of Cline with the Jetstream LLM (`gemma-4-31b-it`) on `cloudmesh-ai-vm` `dev3`, including checking its answer against the code, and a terminal recording: `ls ~/work`, SSH-key access to GitHub, fork `Shabbir04/cloudmesh-ai-vm` (origin) with `cloudmesh-ai/cloudmesh-ai-vm` (upstream), and an SSH clone. All repos in `~/work` now use SSH remotes. My own first check of Cline's answer was wrong (there are two identical copies of `ui.py`), so I posted a correction.
* **Jetstream:** smoke test on `dev3` @ `2765574` with Python 3.15.2: 1 failed, 1 passed. Fixes: [PR #141](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/141) ([#140](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/issues/140), full VM names in `cmx vm list`, the failure from Nov 5) and [PR #143](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/143) ([#142](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/issues/142), floating IP shown in `cmx vm list`). Evidence for the `key_path` SSH problem from Nov 5 added to [#131](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/issues/131#issuecomment-7003525688).
* **Multipass:** smoke test passed (45 s). [PR #145](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/145) ([#144](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/issues/144)): `cmx vm start <name>` resumes a stopped Multipass VM again (the behavior from my issue #49).
* **Chameleon:** smoke test skipped. The server went to ERROR (`No valid host was found`), `cmx` did not detect it and left the ERROR VM and an active lease behind (removed by hand). Reproduction and a pseudo algorithm posted on [#125](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/issues/125#issuecomment-7004189242). Released the floating IP left over from the Nov 5 test.
* **Install on `dev3`:** `make install` fails because ChameleonCloud renamed `ccauth` to `chameleon-ccauth` (#128). Fixed locally by renaming the dependency; not committed, waiting for the upstream fix.

## Week of Nov 5, 2026

* **Jetstream LLM in Cline:** Cline 4.1.26 in VS Code is connected to the Jetstream LLM (`gemma-4-31b-it`, OpenAI-compatible API at `https://llm.jetstream-cloud.org/api`). Key and chat tested on Nov 5 ([screenshot](images/cline-jetstream-2026-11-05.png): Cline runs a command and asks before reading a file).
* **Multi-cloud smoke tests** on `cloudmesh-ai-vm` `dev3` (9732e92) with Python 3.15.2, `make multipass|chameleon|jetstream`:
  * Multipass: **passed** (33 s).
  * Chameleon KVM@TACC: start, list, stop, delete, images and flavors work; the key-upload step is skipped (`key_path` means the public key in cmx but the private key in the test) and the floating IP is not released (CHI 404). Issues with action plans to be filed after class.
  * Jetstream: the VM starts, gets a floating IP and SSH works; the lifecycle test fails because `cmx vm list` shortens long VM names in its table. Issue to be filed after class.
* **Python 3.12+ (@181):** the project now requires `>=3.12` (6 tests pass on 3.13), the W4.4 venv was rebuilt with 3.13, and the class code runs on 3.15.2 as `dev3` requires.
* **Time and availability (@174):** reply to follow after class.
* **Public cloud (W7.1):** AWS is not set up yet.

## Week of Oct 29, 2026

* Project layout like `cloudmesh-ai-llm-mock`: [`src/inferscale/`](../src/inferscale), [`Makefile`](../Makefile), [`pyproject.toml`](../pyproject.toml), MkDocs in [`docs/`](../docs). 6 unit tests pass (`make test`).
* Used the Jetstream LLM to review the project ([llm-review.md](llm-review/llm-review.md), script [`llm_review.py`](llm-review/llm_review.py)): applied 3 of its 10 suggestions, rejected or postponed 7 with reasons.
* Added the [12-slide presentation](../project/presentation/InferScale-Presentation.pdf) and extended [project.md](../project/project.md) (PostgreSQL data tier, requirements, API, login security, testing plan).

## Week of Oct 15, 2026 (Week 7)

* Rewrote [project.md](../project/project.md) for one inference service on three clouds with `cmx vm` (architecture diagram, Prometheus and Grafana monitoring, frontend tier).
* Opened [cloudmesh-ai-vm#66](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/pull/66): `cmx vm ip assign` / `ip release`, tested on Chameleon; merged into `dev2` on Oct 19.
* Wrote the [W7.2 summary of my cmx contributions](../README.md#w72-summary-my-contributions-to-cmx-cloudmesh-ai-vm).
* My issues [#49](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/issues/49) and [#50](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/issues/50) were fixed (Oct 12); [#48](https://github.com/cloudmesh-ai/cloudmesh-ai-vm/issues/48) was closed on Oct 24.
