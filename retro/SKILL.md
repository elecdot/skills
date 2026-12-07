---
name: retro
description: Review tasks and conversations for lessons about prompts, agent behavior, and repository design.
disable-model-invocation: true
---

Switch to the retrospective. Review the tasks or conversations the user
specifies, using the current conversation when no scope is given.

1. Locate any past conversations in scope. Reconstruct the relevant moments
   from the original exchanges, execution records, and artifacts. Consider
   what was knowable at the time, what helped, where the work drifted, and
   what was already settled or fixed. Distinguish acceptance of the result
   from adoption of the process.

2. Raise a finding when task evidence reveals a concrete design problem, a
   reusable practice, or a choice with meaningfully different consequences.
   Consider reasonable readings of the original prompt and setup. Distinguish
   observed effects from possible causes. Keep each claim within the context
   its evidence supports and name gaps that affect the conclusion. Group
   examples that turn on the same decision. For a cross-task finding, compare
   the circumstances of the tasks that support it. Count an exchange shared
   by conversation branches as one observation.

3. Locate where the lesson can help. For a prompt lesson, show a small change
   in wording or interaction that the user could make in a similar task.
   Before recommending durable agent instructions, apply
   [writing-for-agents](../writing-for-agents/SKILL.md). For a repository
   design issue, explain the effect on its users, including cases where the
   agent followed the design correctly.

4. Report each qualifying finding with enough evidence for the user to judge
   it now or revisit it later. For past work, point back to the source
   conversations or records. A small detour that corrected itself may warrant
   one sentence. When a preference matters, show the concrete situations that
   call for different behavior and leave the choice with the user. If nothing
   qualifies, say so. Apply changes when requested.
