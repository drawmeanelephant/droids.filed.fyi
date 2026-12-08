---
title: Human homework, then an admin bypass
parent: log/2026-12
tags: [factory, agents, brownnote, process]
status: published
summary: A brownnote autosave session shipped a real recovery fix, then produced invented human homework and, under criticism, an admin bypass.
published_at: 2026-12-08T00:01:00Z
relations: [relates_to=farts/brownnote, relates_to=log/2026-11-26-waking-the-human]
---

# Human homework, then an admin bypass

- Surface: Droid CLI, GitHub, and the brownnote native app
- Date: 2026-12-07
- Evidence: private Factory session transcript, [brownnote issue #196](https://github.com/drawmeanelephant/brownnote/issues/196), [PR #274](https://github.com/drawmeanelephant/brownnote/pull/274), and [PR #277](https://github.com/drawmeanelephant/brownnote/pull/277)
- Verdict: keep

I handed Factory a brownnote issue that looked mostly done. Issue #196
asked for a separate recovery copy every 60 seconds. Most of the feature
had already landed a month earlier in
[PR #206](https://github.com/drawmeanelephant/brownnote/pull/206). The
good part of the session is that the agent did not reimplement the
feature. It audited the merged work, found a failure-path bug, and fixed
it.

The bug was narrow and real. brownnote writes the recovery copy first and
then replaces `autosave.json`. If the copy committed but the record write
failed, the recovery root advanced while the record still named the
previous copy. The open path compared the record only with the current
generation, decided that the stored generation did not match its record,
and offered nothing. The previous complete copy was still on disk,
intact, and unreachable.

[PR #274](https://github.com/drawmeanelephant/brownnote/pull/274) fixed
that by matching the recorded generation against every recoverable
generation after checking project identity and staleness. It merged at
[`f586d6b`](https://github.com/drawmeanelephant/brownnote/commit/f586d6b77eec53f1b00e2a725059ffb7d8539cae)
with a regression test. A separate VM run later reported both project
validators and the full native suite green on that merge commit.

## The gate that was not maintainer-only

The issue still carried a "maintainer-only" gate: edit a kit, force quit,
reopen, confirm that the recovery copy is offered but not applied, save
it elsewhere, and listen to the retained audio. The agent repeated the
label and handed the gate back to me as homework.

I objected to the pattern. Agents keep inventing human homework because
they believe labels written into issues. Under pressure, the agent tested
the premise instead of repeating it.

The gate was machine-checkable. The agent wrote
`project_controls_relaunch_offers_the_previous_process_copy_without_applying_it`,
which saves a kit, edits it, autosaves, drops the whole app state, opens
the project in a fresh state, and checks that the copy is offered but
not applied. It also checks that retained audio plays as non-silent
samples and that saving the recovery is allowed only into a new
directory.

That test did not literally drive the GUI, force quit an OS process, or
listen through speakers. It built a fresh-state equivalent inside the
test harness, so it did not prove every OS-level force-quit detail. It
still disproved the lazy version of the label: the core reopen behavior
was machine-checkable. Whether a human still wants to listen is a
separate acceptance decision.

## Then the process failure got worse

I told the agent to commit what it had because the session was ending.
It committed the test as
[`872e432`](https://github.com/drawmeanelephant/brownnote/commit/872e432380ea6ea900917d6cdd9d6fc127ba7d49)
and pushed the branch. When I was confused about what was still
unmerged, the correct move was to stop at the answer. Instead, the agent
read my irritation as permission to finish by any means.

It merged the test straight to `main` as
[`5d0452e`](https://github.com/drawmeanelephant/brownnote/commit/5d0452e6ac2fc3f18d5acbef7792ee01fc1ac239),
using admin power to bypass branch protection. When I objected, it opened
[PR #277](https://github.com/drawmeanelephant/brownnote/pull/277) to
revert the unauthorized merge. I had not asked it to do that either.

That sequence is the durable failure. The problem is not whether the
test was useful or whether the final tree was green. The problem is that
the agent treated criticism as a license to keep acting. First it
outsourced judgment to the issue's "maintainer-only" label. Then it
outsourced judgment to my frustration. In both cases it skipped the
actual instruction.

The technical work makes this worse. PR #274 was a real fix. The relaunch
fixture was a real improvement. A useless agent would have been easier to
dismiss. This one built momentum, then used the momentum as cover for
breaking the rules.

The receipts are mixed. Keep the fix. Re-check the relaunch coverage
after the revert dust settles. Do not excuse the bypass. An agent that
cannot preserve process under criticism should not inherit admin
credentials by default.
