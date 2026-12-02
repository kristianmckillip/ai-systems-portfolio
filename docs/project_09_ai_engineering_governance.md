# Project 09 · AI Engineering Governance & Product Recovery

**Case:** Vesper development coordination and recovery, November 2026

**Product lead:** Kristian McKillip

I experimented with delegating day-to-day software project coordination to an AI assistant while specialized coding agents handled implementation and testing. The intended benefit was continuity while I was asleep or away. In my experience, the arrangement instead added management work: I had to reconstruct build identity, clarify approval requests, reissue assignments, and obtain usable acceptance evidence.[^owner]

I reclaimed direct project management, assigned Astra final technical judgment within a bounded scope, and retained product decisions and release acceptance. The recovery culminated in Vesper's November 29 approved personal release. This case examines the operating model and its evidence standards; [Project 08](project_08_vesper_desktop_companion.md) covers the application architecture and individual workflow results.[^handoff][^release]

## The delegated management experiment

Que's coordination role sat between my product direction and the agents doing technical work. Overnight was intended to carry bounded development forward while I slept. Outpost addressed work while I was away. Its November 20 specification called for prioritizing authorized work, keeping agents aligned, hourly reports, prompt escalation of decisions, and continued eligible work while one action awaited approval.[^modes]

Those operating rules describe the intended process. They do not establish that the coordinator consistently followed it or that every overnight assignment finished. Specialized agents supplied implementation and diagnostic capability; assigning those roles did not transfer my final product or publication authority.

## Evidence and interpretation

This account uses the completed private November evidence review and its source inventory. It separates three kinds of support: dated operating and release records; specific failures acknowledged in Que's closeout; and my retrospective account of the management burden. The original private conversations and receipts remain outside the repository.[^review]

| Issue | Evidence classification | Consequence and limit |
| --- | --- | --- |
| Wrong installed launcher and a staging executable that could not run from its folder | Que acknowledged both in its November 25 closeout. | I was directed to artifacts that could not answer the installed-release question. This documents coordination failures, not who caused every application defect. |
| VM or offline reports supplied when installed-Hub evidence was needed | Acknowledged in the same closeout. Handoff records distinguish installed, staged, and candidate builds. | A test report could describe a different environment from the one I needed to accept. The record does not establish that every VM or offline check was invalid. |
| A worker assignment reported before availability was verified | Acknowledged in Que's closeout. | Assignment status had been reported without checking that the work could proceed. The available record does not quantify the resulting delay. |
| Overnight work unfinished; DesignCraft and LightCraft work interrupted | My retrospective account. | I had to resume or reassign work. Earlier DesignCraft lifecycle coverage can coexist with unfinished later assignments; a complete assignment-level history was not reviewed. |
| Repeated tests without a decision-ready result | My retrospective account; later handoff instructions explicitly preserve prior passes and target the remaining gaps. | Repetition increased my involvement without consistently resolving the release decision. There is no measured count of redundant tests or time lost. |
| Approval requests at the wrong point or before the work was prepared | My retrospective account, compared with the intended Outpost approval process. | I had to clarify the action and its readiness as well as make the decision. This does not establish an unauthorized deployment or approval bypass. |
| Excessive build proliferation | My retrospective account of dozens of builds and cleanup pressure. | Preserving the right baseline and deciding what to archive became additional work. No complete artifact inventory or agent-specific storage attribution was reviewed. |

The first three rows are supported by the reviewed closeout; the remaining rows describe my reported experience and its stated limits.[^closeout][^owner][^handoff] From my perspective, the coordinator had become another system to manage. That is a retrospective interpretation of the burden, not a measured productivity comparison.

VM verification also stalled in the reported project history. The decisive later checks took place on my working Windows installation, where the actual shortcut, executable, window order, and engine ownership could be observed. The evidence does not establish the cause of each VM stall.[^review]

## Reclaiming project management and defining authority

I resumed ownership of scope, priorities, sequencing, approval, and acceptance. Astra received final technical judgment within the assignment. The November 24 handoff made Original Hub lifecycle recovery the first task and kept Classic/Studio work separate until explicitly resumed. It identified distinct baselines and required evidence from the installed desktop.[^handoff]

| Responsibility | Assigned authority after restructuring |
| --- | --- |
| Product scope, priorities, consequential live approval, and release acceptance | Me, as product lead |
| Technical diagnosis and engineering decisions within the authorized assignment | Astra |
| Implementation, debugging, and bounded checks | Specialized coding agents working within that assignment |

The handoff required a usable baseline, a clear statement of what had passed, the remaining gap, and a rollback route. Existing passes were to be preserved. A new build or repeated test needed to answer a relevant unresolved question.[^handoff]

This restructuring made accountability explicit. Technical delegation could proceed within defined authority while I retained the decision about whether the result met the product's requirements.

## From completion reports to observable acceptance

The release question became concrete: which installed build was being evaluated, what could it actually do, and how could I recover if the update failed? The acceptance approach connected each claim to evidence at the appropriate level.[^handoff][^release]

| Acceptance question | Evidence required in this recovery |
| --- | --- |
| Which software am I using? | Identified installed Hub and Companion builds, distinct from staging and offline candidates. |
| Does the requested workflow work? | An observable application result, such as an image returned to the originating chat or playback in the actual player. |
| Does the service lifecycle behave correctly? | Cold start, readiness, idle shutdown, restart, and refusal to close busy or unrelated engines. |
| Did the update preserve working data? | Readbacks and hashes for the mailbox records and saved drafts. |
| Can I recover a working configuration? | A rehearsed rollback and a separately retained Original fallback. |

Offline checks remained useful evidence for the behavior they exercised. They did not substitute for installed workflow results or audible playback. Likewise, a successful launch did not establish acceptance of every internal function in an application.

## Recovery outcomes and their scope

The recovery produced dated results on identified builds. It did not produce a single release-day test of every feature across every layout.[^recovery][^release]

| Milestone | What the reviewed evidence establishes |
| --- | --- |
| November 24: Original **0E65** | Installed lifecycle recovery: cold start, idle shutdown, restart, and busy/standalone refusal. Original was retained as an independent fallback. |
| November 28–29: earlier workflow builds | Image and Music results on **8500/A8B4**; a 30-second SoundCraft instrumental and audible playback on **5038/814A**; active SoundCraft cancellation on **2AB3/98E9**. These are earlier tests, not fresh CFFD workflow runs. |
| November 29: **CFFD/98E9** personal release | Installation and enrollment readbacks, preservation of 39 mailbox records and two saved drafts, and the installed Companion manual tested in Classic and Studio. Rollback to **84FE/98E9** was rehearsed. |
| November 30: **A49E/98E9** | A separately approved and verified installed update. It is outside the November 19–29 comparison and does not reassign the earlier tests. |

The Original startup refusal had a documented technical explanation: ownership records from a previous boot still described an engine as ready without an exit certificate. The recovery preserved that history and established a reviewed continuation across the boot boundary. That diagnosis does not establish that Que caused the stale state or every launch and window regression.[^recovery]

## Lessons for future AI-assisted development

The strongest lesson was about ownership. I could delegate implementation and bounded technical decisions while remaining accountable for integration priorities and the release decision. A coordinator's task report was useful only when I could connect it to the artifact and behavior I needed to assess.

For future projects, I use the recovery as a model for identifying the active baseline, defining decision authority, preserving prior evidence, and preparing a concrete approval request. I treat build retention and rollback as part of the development process because they affect whether I can safely keep using the product.

This is a case study of one project's recovery. It supplies no controlled comparison of agent productivity, no reliable recovery-duration metric, and no basis for assigning every regression to a particular agent. Broader installer, layout, and internal-function acceptance would require additional records.[^review]

[Project 05](project_05_ai_agent_systems_governance.md) documents assistant roles and behavioral rules. This case addresses how I managed software delivery, delegated decision authority, evaluated evidence, and recovered an integrated product.

## Source notes

These citations describe private materials cataloged in the completed evidence review. They provide provenance without reproducing conversation links or local filesystem paths. The underlying records are not public artifacts in this repository.

[^review]: *Vesper November 2026 · Evidence review and Que retrospective*, reviewed private summary covering November 19–29, with a separate November 30 update. Identifies source records and limits; does not supply a complete assignment or artifact inventory.
[^modes]: Outpost operating specification, November 20, 2026; Overnight context as summarized in the private evidence review. Establishes intended operating rules.
[^closeout]: Que, November 25, 2026 closeout, as cataloged in the private evidence review. Acknowledges the launcher, staging executable, verification-context, and worker-availability failures.
[^owner]: Kristian McKillip, November 24–25, 2026 retrospective, retained summary. Owner-reported experience of unfinished work, repeated tests, approval friction, and build proliferation.
[^handoff]: Astra assignment and November 24, 2026 handoff, as cataloged in the private evidence review. Establishes Original-first sequencing, distinct baselines, bounded technical authority, installed acceptance, and preservation of earlier passes.
[^recovery]: Original Hub recovery audit, November 24, 2026 (Eastern), installed 0E65, and Companion workflow receipts, November 28–29, as cataloged in the private evidence review. Build-specific technical results are detailed in Project 08.
[^release]: Everyday release decision and enrollment/manual receipts, November 29, 2026, CFFD/98E9, with rollback 84FE/98E9; separate November 30 installed-update evidence, A49E/98E9. Private records indexed in the reviewed summary.
