# To Obsidian

Use [`$to-obsidian`](SKILL.md) when a conversation, an example, or a
question is worth returning to. Start where the thought occurred, or
begin a fresh review from the vault.

## Examples

- `$to-obsidian` — recover the thread of this discussion and suggest what
  to keep. A review alone leaves the vault unchanged.
- `$to-obsidian Keep this counterexample in the existing reading note, then continue the proof.`
- `$to-obsidian This article prompted a different question. Help me work out what belongs in the vault.`
- `$to-obsidian Let's revisit last week's Codex chats in this project. Show me possible threads first.`

You can start with one fragment you remember. Ask to revisit a passage,
correct the interpretation, try another way of explaining it, or return
to the overview. There is no need to finish the whole map. If all you
need is an attributed explanation to study later, say so.

## Where the behavior lives

The [Codex invocation policy](agents/openai.yaml) keeps this skill
explicit. Other clients may handle activation differently. This personal
skill governs review and selection. [History](references/history.md)
depends on the host's tools. It cannot recover missing turns or attachments,
and a client may return extra fields even for a listing.

The [vault route](references/vault.md) identifies the author's checkout
and points to its rules. Keep placement, creation, reading routes, and
checks in that repository. Use local skills there even from another
project. On Windows and WSL, check read access, write access, and desktop
integration separately.

## Maintenance

When changing the skill, try a quick write in a disposable vault, a
long discussion with a retracted claim, and a brief exchange about a
source. Check whether the author can spot missed ideas, distinguish
their own conclusions from quoted advice, and return to the result
without reading the chat. Exercise history discovery with synthetic
summary and preview fields. Check that none reach the overview.

Everyday reuse of prior knowledge (`with-obsidian`) is a separate design.
Reconsider `vibe-write` if agents repeatedly draft too early,
miss requests to act, or fail to resume the original work. A cross-project
pointer earns its place only when someone can maintain it.
