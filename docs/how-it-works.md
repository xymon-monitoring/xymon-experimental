# How xymon-experimental works

For whoever maintains this repository. What it is and how to try it are in the [README](../README.md).

## What goes in

Every pull request there that is open, not a draft, has a milestone, and is
based on `main` or on the branch of another such pull request. A draft or a
pull request without a milestone stays out until that changes.

## In what order

By milestone, then by number, each pull request after the ones it depends on.
Its dependencies are its `Depends-on: #N` lines and, when it is based on
another pull request's branch, that pull request. A dependency already merged
upstream is met: its changes are in `main`.

Each pull request is merged as it stands, unless its branch carries copies of
a dependency that has since changed: then only its own commits are
cherry-picked — those whose subject none of its dependencies' commits have.

A branch ends at each milestone: `experimental/4.3.31` holds the 4.3.31 pull
requests, `experimental/4.3.32` those and the 4.3.32 ones, and so on.

## Conflicts

A conflict resolved once is resolved again the same way: git's `rerere`
replays the resolutions kept on the `rerere-cache` branch. A file a pull request
deletes is deleted, even where an earlier pull request edited it: rerere does
not record that kind of conflict, and the deletion is the pull request's intent. A conflict it has
not seen leaves that pull request out of the build, with every pull request
that depends on it, and the report says which and why. The build goes on.
A git command that fails for another reason (a missing commit, say) leaves
the pull request out the same way, reported as an error, never as resolved.

To add a resolution: run `scripts/select.sh` and `scripts/integrate.sh` in a
clone of xymon with the pull request heads fetched as `refs/pr/N` and
`rerere-cache`'s `rr-cache/` copied into `.git/rr-cache`; redo the merge that
conflicts with `-c rerere.enabled=true`, resolve it, commit it, and open a
pull request here adding the new `.git/rr-cache` entries to `rerere-cache`.

## Glue

Some changes are needed only when several pull requests meet — a test of one
that relies on a setting another adds, a count each one raises by one. They
are not conflicts git can see, so they live in `glue/` as patches whose first
line names the pull requests they join:

    Needs: #219 #406

A glue patch is applied at the end of the first milestone by which every pull
request it names is in the build or already merged upstream, so each milestone
branch carries the glue it needs. One is added or changed by a pull
request here.

## Making a preview

The `experimental preview` workflow, run by hand for a milestone, tags
`experimental/<milestone>` as `preview-<milestone>-<N>`, makes its two
tarballs as xymon's own releases are made, and drafts a pre-release that
lists each pull request and what changed since the preview before. It starts
the lanes on the same commit, on every release of each family unless such
lanes ran there already, and `experimental lanes` publishes the draft
once every lane on that commit has passed, whatever the milestone -- on its
night run only (scheduled at 01:47 UTC, started hours later), never on the looks that
follow a lane run or a promotion. The newest milestone's weekly preview is
made and published by that night run too. A draft whose lanes did not all
pass stays a draft; publishing by hand (`publish` on `experimental preview`,
or `gh release edit --draft=false`) is not affected.

A pull request merged upstream as it was needs no new preview: the code is the
same, only reviewed now.

## Output

Each run of the `experimental build` workflow leaves, as an artifact, the
report (`EXPERIMENTAL.md`, also on the run's summary page), the plan, and a
git bundle of the milestones; and it pushes each milestone, with the CI of
`cmake/bootstrap` on top, to `candidate/<milestone>`, where the `build` and
`tests` workflows run.

`experimental promote` then moves `experimental/<milestone>` to a candidate
once both have passed. A candidate that fails moves nothing: the branch keeps
the last build that passed, and comparing it with `candidate/<milestone>`
shows whether it is behind. When the oldest milestone moves -- the release
being driven, which the later milestones stack on -- the lanes are started on
it, so that release has a lane result of its own every day it changes. The
later milestones' lanes are chained by `experimental lanes`, one milestone at a
time, since the macOS runners the organisation gets at once are few: once
every lane on a milestone's commit has finished, passed or not, the next
milestone's start if its commit has none yet. By day the chain goes on to the
second milestone only; during the night chain, through to the newest. The
night chain is started by the night run of `experimental lanes` (scheduled at
01:47 UTC) on the first milestone after the oldest whose commit has no lanes,
unless lanes are running already, in which case it goes on from those, and it
lasts six hours from when that run really started. GitHub starts this
repository's schedules hours late (the 01:47 UTC one around 08:00 in November
2026), so the chain is timed from the run, not by the clock
(`scripts/night.sh`). `scripts/chain.sh` makes these decisions, and
`tests/chain-next.sh` pins them. With one milestone open, the oldest's lanes
are all there is.

A family is several releases -- FreeBSD 14.3 to 15.1, five of them -- and the
server lanes of the sixteen families are 47 VMs, each installing Xymon and
running its test suite. The promotion and the day chain start the lanes on the
newest release of each family only, 16 lanes: a change is usually checked well
enough on one release, and the oldest milestone's lanes start each time its
branch moves, several times on a busy day. Every release runs where the time
is there to spend: the night chain, which is scheduled, on every milestone;
the newest milestone's lanes by day, since its weekly preview is published
from them; and the lanes a preview starts. A start by hand is the short check:
`start-lanes.sh REPO MILESTONE` runs the newest release, 16 lanes; `ends`
asks for the newest and the oldest release each family lists, 29 lanes, and
`all` for every release. Only
runs on every release count towards publishing a preview
(`scripts/full-lane-runs.sh`); a run on some releases says so in its name,
"(newest)" or "(ends)". `scripts/start-lanes.sh` starts them all and
`tests/start-lanes.sh` pins it.

Lanes still running on the oldest milestone are cancelled as soon as a
candidate with different code is pushed: they test code about to be replaced,
and hold the runners the candidate's `build` and `tests` would queue for. The
lanes report skips that milestone until the candidate is promoted. If it fails,
the milestone has no lane results until a build passes. A rebuild of the same
code cancels nothing, and another milestone's lanes (chained ones, a
preview's) are left alone. Whenever lanes are started on a milestone, those
still running on an earlier commit of its branch are cancelled first.

A released milestone is retired by the build. Once it is closed on
`xymon-monitoring/xymon` and the build integrated no pull request for it --
none open, or only drafts and pull requests it does not select -- the build
writes nothing for it and deletes its `candidate/<milestone>` and
`experimental/<milestone>`; a closed milestone is one of the build's inputs,
so the next scheduled build after the milestone is closed runs, rather than
skipping as unchanged, and retires it. Closing a milestone starts nothing by
itself. Left in place, the branch
would stay at the last pre-release build, be taken for the oldest milestone
-- the release being driven -- and so hold the daily lanes the real one should
have. Its preview releases stay, as the record of what was tested. A milestone
emptied by merges alone, but still open, is not retired: it is still being
driven.

Pushing needs a deploy key with write access, kept as the secret
`EXPERIMENTAL_DEPLOY_KEY` of the `publish` environment, which only workflows
running from `main` can use. A workflow token cannot push commits that touch
`.github/workflows`, and every Xymon branch does.

## When something is left out

Each left-out pull request, and each glue patch that no longer applies, is a
warning on the run's page, and the run fails once the branches are published:
a red run in the list, and GitHub's failure email to whoever last edited the
schedule.

The issue "Experimental build: current state" is rewritten by every run with
the latest report, what is left out at the top and the "Lanes" block, written
by `experimental lanes`, carried over. The body is the current state, with
what was left out before that set last changed; its edit history keeps the
earlier ones. Nothing comments on the issue.

A glue patch whose change is already in main -- the pull requests it joins
have merged with it -- is reported as obsolete, a notice rather than a
failure: delete it from `glue/`.

## Lanes

Each time a lane run finishes, and once a day as a safety net, `experimental
lanes` looks at the lane runs on each `experimental/<milestone>` branch's
current commit. A lane run's completion cannot start it -- those runs are
started with the workflow token, and GitHub starts no workflow from events that
token causes -- so each lane run's last job dispatches it instead, which that
token may do. A lane GitHub cancelled because no runner
took it -- macOS arm64 runners are short -- is run again, once, when that is
the only kind of miss in its run; a lane that failed is not, since running it
until it passes would hide the intermittent problems the lanes exist to find.
A lane run has finished when each of its jobs has a result; the run's own
status is not waited for, since GitHub can leave it "in progress" long after
the last job ended. Once every lane run for the branch's current commit has
finished, the "Lanes" block of the status issue's body gets the milestone's
row. Its columns are the branch's current commit (the head); the state of the
head's lanes (done, running, or what it waits for); the last result; and the
result before it, which a new result moves there. The
last result gives the commit it is for, how many lanes passed, each lane that
did not by name with its result, how many passed only on a rerun, and when
the last of them finished, linked to the runs. The last column is the
milestone's newest preview, published or still a draft. The last result stays
while a newer commit's lanes run or wait, and while a candidate replacing the
oldest milestone is under test, so the head and the last result's commit can
differ. A milestone whose head has no lanes yet says what it waits for: the
oldest milestone's lanes, or the night run. Nothing comments on the issue.
The workflow's `dry_run` input prints the block on the run's summary instead
of writing it.

## When it runs

Every day at 00:17 UTC, and on demand. A scheduled run first hashes what the
build depends on -- the eligible pull requests (number, head, milestone,
base, `Depends-on:` lines), `main`, `rerere-cache` and this repository's
`glue/` and `scripts/` -- and stops within seconds when the hash matches the
last build that published. A change to the CI overlay (`cmake/bootstrap`) or to
this repository's workflows does not count: it changes how the lanes run, not
what they test, so it waits for the next build that has something new to test.
A manual run always builds, unless `if_changed` is set, and applies such a
change at once.

A manual run can stop at a milestone with `max_milestone` (e.g. `4.3.31`), to
rebuild one milestone's preview without the lanes of the later ones. The
milestones stack, so the later ones are simply not built: their `candidate/`
and `experimental/` branches keep what they had, and the status issue says the
build was partial. Such a run stores no hash, so the next scheduled run still
builds them all, and it cancels no lanes.

GitHub pauses a scheduled workflow after 60 days without a commit to the
repository, and this one only gets commits when its scripts or glue change.
Each run therefore calls GitHub's "enable workflow" for itself, which resets
that count, as keepalive actions do instead of committing. Should GitHub
still pause it, it says so by notification, and the workflow's page has a
button to enable it again.
