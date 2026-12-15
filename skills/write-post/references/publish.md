# Before and after publishing

Publishing puts the post on the public internet under the user's name, counts against a
daily limit, and reaches readers at once. These checks are cheap; a post that went out with
a stale price is not.

## Checks before asking "이대로 공개할까요?"

1. **Facts that move.** If you can search, re-check prices, versions, limits, release
   status, dates, "지금은 무료" claims - most of all when the draft was written on another
   day or from memory. Fix what changed, keep the "2026년 10월 기준" date beside it, and
   say in one line what you corrected. Can't search → say which facts are "as of" when.
   Never change the user's own results ("한 문장에 10초" is a measurement).
2. **Title** - what someone would type into a search box, the term near the front
   ([seo.md](../../../shared/seo.md)).
3. **Opening** answers the title in the first two or three sentences.
4. **Summary** - the 3줄 요약 on the note (`get_note` shows it, with the user's edits -
   keep their wording). If what the post says changed, or there is none, write one (one
   lead sentence, up to three "- " lines, plain text, at most 500 characters) and save it
   with `update_note` (`pageId`, `summary` only). If the note is already published, its
   summary is live: show old and new and get a yes first.
5. **Tags**: up to five search words (`로컬LLM`, `Ollama`), not filing labels (`AI`, `TIL`).
6. **One topic.** Two posts' worth → offer to split.
7. **Links** - pages you opened; the user's own posts by `publicUrl` only (never null, never
   their `url`).
8. **Footnotes** match: every `[^n]` has its line under `## 참고`, every line is cited, no
   `[^1, 2]`. The user's editor changes may have broken this.
9. **The private-details check** in [private.md](../../../shared/private.md) - the one check
   that stops a publish the request already said yes to.

Then, unless the request already counts as the yes ("5. Publish" in the skill), ask once:
"이대로 공개할까요?" Only a clear yes publishes.

## Publishing

`publish_note` with the note's `pageId` (never a second copy), its `summary`, `tags`, the
cover you drew on the yes as `thumbnailUrl` ([cover.md](../../../shared/cover.md) - not when
it has a cover or a photo of their own), `aiGenerated: true` when you drafted the body
(the mark can't be removed later, which is fine because it is true), and `content` only
if the body changed since saving. Every post gets a cover without asking - every extra
question before publishing is a reason to stop.

Report the URL, one share line in the post's own voice (it goes out under their name),
and one offer - nothing more; say in the link line when you wrote the summary at check 4:

> 올렸어요: <publicUrl> (대표 이미지도 만들어 넣었어요)
> 공유용 한 줄: "맥북 에어 8GB로 로컬 LLM 돌려 봤더니, 느리지만 문서 요약엔 쓸 만했어요."
> 스레드·링크드인 같은 SNS용 문구도 만들어 드릴까요?

A yes goes to share-post.

## If a call fails

| Error | What to do |
|---|---|
| insufficient permissions / `mcp:publish` | Approved without publishing: they reconnect Tilnote and allow publishing; retrying won't help |
| content too short | Below the minimum. Keep it private; don't pad |
| daily limit | Shared with the Tilnote website. Keep it private; it can go out after the reset the error names (00:00 Korea time = 15:00 UTC), given in the user's time zone |
| did not pass the publish check | Tilnote's spam check stopped it. A draft stays private; a live post republished for summary, tags or cover is now off the blog - say so. Don't reword to get past it or retry without their OK |
| wiki or clip page | Those pages can't be published |

Spam control is the server's job, not yours. Don't lecture.

## Changing it later

A private draft changes as in "Talk and revise". A published post changes live at once:

- "고쳐줘" → `edit_note` on it (`find` for a typo or word, `target_id` for a paragraph);
  report where in their words, never a block id. Apply at once only what they spelled
  out; for wording of your own, `preview_note_edit` first, show the change, ask "이대로
  반영할까요?", and on a yes send the same arguments to `edit_note`.
- Title → `edit_note` with `title` (and `operations: []` if nothing else).
- New summary, tags or cover → `publish_note` again with the same `pageId` and only those
  fields; it keeps the publish date and notifies no one. "표지 바꿔줘" → a new cover
  ([cover.md](../../../shared/cover.md)) with what they asked for, republished with only
  `thumbnailUrl`.
- "이 글에 사진 넣고 싶어" → [photos.md](../../../shared/photos.md); show where each goes and
  ask before it goes live.
- Bringing it up to date, making it easier to find → upgrade-post.
- "아까 버전으로", "AI가 고치기 전으로" → `list_note_versions`. One clear match (one recent
  AI change) → `restore_note_version` and name the other recent versions; otherwise show
  the two or three likeliest and restore the one they pick. An app's edits within about
  10 minutes are one version: when this conversation changed the note more than once,
  `get_note_version` it and compare first, and if more would go back than asked, say so
  ("이 판으로 돌리면 아까 넣은 ○○도 같이 빠져요") and restore on a yes. To undo only the
  last change, use its `edit_note` undo line. Tilnote keeps the latest 20 versions plus
  the first of each day for 30 days, and a restore saves the current state first - say it
  can be undone. Status, tags and cover stay.
- "내려줘" → `unpublish_note`; the note stays a private draft. Delete only on an explicit
  ask to destroy it - that can't be undone.
