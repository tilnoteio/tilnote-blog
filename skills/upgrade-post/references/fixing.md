# Fixing a post after publishing

Once a post is public, most requests have two tools that sound right and only one that is.
Pick by what the user can get back afterwards.

## Fix the text

"오타 고쳐줘", "이 문단 바꿔줘", "방금 올린 글 고쳐줘" → one `edit_note` with only what
changes; the post stays published and the fix is live at once - nothing to republish.

- A typo or word → `find` with a short phrase quoted from one line, `content` fixed; the
  same word everywhere → `find` with `replaceAll: true` (and `expectedCount` when known),
  then say how many changed; a paragraph → `target_id` from `get_note_blocks`; one
  heading's part → `section`; the title → `title` (with `operations: []` if nothing else).
  Several fixes go in one call.
- Apply at once only what the user spelled out (typos, spacing, a sentence or title they
  gave). Rewording of your own → `preview_note_edit` the arguments, show what changes
  where, ask "이대로 반영할까요?", and on a yes send the same arguments to `edit_note` (no
  `confirm` or `save` field). "최신 내용으로 고쳐줘" is the upgrade (SKILL.md).
- Report in the user's words - the result's `paragraph 4 under "설치 방법"` is `"설치 방법"
  절 넷째 문단`, `list item 2 under "준비물"` is `"준비물" 목록 둘째 줄` - double quotes,
  never 「」, never a block id.
- "방금 고친 거 되돌려줘" → the `edit_note` result's undo line; further back → versions
  below.

## Title, summary, tags, cover

Title → `edit_note` with `title`. Summary, tags or cover → `publish_note` again with the
same `pageId` and only those fields (a new cover as in [cover.md](../../../shared/cover.md)).
This republish keeps the publish date, notifies no one, isn't counted or stopped by the
daily limit, and runs Tilnote's publish check again - if that stops it, the post is off the
blog (SKILL.md, "When a call fails"). On a draft `publish_note` would publish it - see
"Applying" in SKILL.md.

## Take it down

"내려줘", "비공개로 돌려줘" → **`unpublish_note`**. Say the post is off the blog, the note is
kept as a private draft, and it can go out again any time (same date, no notification). It
is safe to repeat (`alreadyPrivate: true` is not an error). Search engines drop the page on
their next visit - say so if they're worried.

## Delete - only when asked in so many words

`delete_note` moves the note to Tilnote's trash: off the blog, its books and the note list;
for 30 days it can be restored (images and book place included), then it is gone. Only for
"완전히 지워줘", "삭제해줘", "흔적도 없이" - never for "내려줘".

1. Confirm: "'○○' 노트를 지울까요? 휴지통으로 가고, 30일 안에는 틸노트 휴지통에서 되살릴 수
   있어요."
2. On a clear yes, `delete_note` with `confirm: true`.
3. Gone for good right away → they press 완전히 삭제 in the trash; an AI app can't empty it.

Ambiguous ("그거 없애줘") → unpublish, then say the note is kept and can be deleted if that's
what they meant.

## Go back to an earlier version

1. `list_note_versions` with the `pageId`. Tilnote keeps the version before each change (web
   editor, an AI app, Tilnote's own AI) - up to 20 per note, for 30 days.
2. One clear match ("AI가 고치기 전으로" and one recent `replacedBy` `mcp` or `agent` entry -
   it holds the text from just before that change) → restore it and name the other recent
   versions in one line. Otherwise show the two or three likeliest, newest first: when (the
   user's local time), `replacedBy`, and `preview`. An app's edits within about 10 minutes
   are one version: when this conversation changed the note more than once,
   `get_note_version` and compare first; if more would go back than asked, say so ("이 판으로
   돌리면 아까 넣은 ○○도 같이 빠져요") and restore on a yes.
3. `restore_note_version`. The current state is saved first, so the restore can be undone -
   say so.
4. Status, tags and cover don't change; on a published post readers see the restored text
   now - say so.

No versions (older than 30 days, or never changed) → say there is nothing to restore.
