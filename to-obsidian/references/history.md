# Past conversations

Stay within the author's sources, projects, dates, and exclusions. If a
restriction rules out fetching unrelated records, enforce it in the query
or ask for a narrower route. Filtering after retrieval only limits what
enters the model's context.

## Locate

Open an identified conversation directly. For a title, search the permitted
list and resolve ambiguous matches before reading. In open discovery,
surface a small set of original titles with dates, projects, and sources.
Keep vague titles recognizable. A title alone cannot establish the
conversation's contents or value. State coverage and let the author choose
or redirect before reading messages.

In Codex desktop, look for `list_threads` and `read_thread`. In history
mode, page through the requested source (`codex` or `chatgpt`), using
available host or project selectors. Keep lookup IDs and cursors internal.

List responses may include summaries. Even a metadata-only thread read can
include message previews. Select fields **inside the tool call**, before
returning data to the model. If the client cannot separate these, use
specific threads or supplied excerpts instead of broad discovery.

In a compatible JavaScript tool runner, adapt this example to the available
schema. Supply a scoped query and a predicate on the allowed fields. Show
only the selected headers. Never print the raw response.

```js
async function listHeaders(query, include) {
  const result = await tools.mcp__codex_app__list_threads(query)
  if (result.isError) throw Error("Could not list conversations")
  let page = result.structuredContent
  if (!page) {
    try { page = JSON.parse(result.content[0].text) }
    catch { throw Error("Unreadable conversation list") }
  }
  if (!Array.isArray(page?.threads)) throw Error("Unknown list format")
  const headers = page.threads.map(({ id, title, updatedAt, projectId, hostId, kind }) =>
    ({ id, title, updatedAt, projectId, hostId, kind }))
  const scalar = v => v == null || ["string", "number"].includes(typeof v)
  if (headers.some(h => !Object.values(h).every(scalar)) || !scalar(page.nextCursor))
    throw Error("Unexpected header format")
  return { headers: headers.filter(include), cursor: page.nextCursor }
}
```

## Recover

Check order, pagination, and truncation, including item pages within a
turn. For a whole-chat review, cover the accessible exchange. For a selected
point, recover the surrounding question and later corrections. Count shared
exchanges once across branches. Retrieve tool output only when it bears
on the point. Preserve usable locators for important passages.

If access is partial, identify the gap and use the available material.
Ask for missing context only when it would change the result. Where
history tools are unavailable, work from supplied text or an export.
