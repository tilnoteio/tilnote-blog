---
name: writing-style
description: Keeps the user's writing style - who they write for, tone and sentence endings, phrases they like, words they never use, sample sentences - in one private Tilnote note, "내 문체 메모" (tagged tilnote-style), so posts sound like them in any AI app with this plugin and Tilnote. When they write differently for different kinds of posts (a newsletter vs. a how-to blog post), keeps a mode for each kind inside the same note. Learns it from posts the user wrote themselves and from what they say, showing a learned memo and confirming before saving; a rule they state is saved as stated. Use when the user says "remember my writing style", "never use this phrase in my posts", "내 문체 기억해줘", "내 문체 배워줘", "내 글 보고 말투 정리해줘", "내 글 말투 기억해", "앞으로 글에 이 표현 쓰지 마", "블로그 글은 앞으로 '~요'로 써줘", "글은 존댓말로 써줘 앞으로도", "내 문체 메모 보여줘", "블로그 말투는 따로 배워줘", "아까 배운 건 뉴스레터 말투야", "뉴스레터 모드 만들어줘", or corrects the same wording in a post twice and agrees to keep it. Not for how to talk in this chat. The other Tilnote blog skills read this note before writing.
---

# My writing memo (내 문체 메모)

"Write like me" usually lives in one app's memory and is gone in the next. Here it lives
in the user's Tilnote as one private note they can open, edit and delete, and every AI app
with this plugin and Tilnote reads the same note.

Speak in the user's language; Korean lines below are examples to say in it. A user who
doesn't write in Korean gets English headings (`## Voice`, `## Mode: <name>`, `- When:` -
the table in [references/memo-format.md](references/memo-format.md)), and what Korean marks
with endings (존댓말·반말, "~했다"·"~했어요") English marks with register (casual or
formal, contractions, "I", "we" or "you"). Point at an existing memo's headings as they are,
and read a heading in either language as the same section.

## The memo

- One private note, tagged `tilnote-style`, titled `내 문체 메모` (`My writing style`).
  Find it by the tag as in [memo.md](../../shared/memo.md). Never a second one: change it
  with `edit_note` (pointing at sections by heading - `section: "절대 안 쓰는 말"`,
  `section: "모드: 블로그"`), or `create_note` when neither lookup finds it.
- Shape in [references/memo-format.md](references/memo-format.md): 누구에게 쓰나 / 말투 /
  자주 쓰는 표현 / 절대 안 쓰는 말 / 예시 문장 / 모드 / 글에서 짐작한 것 / 고친 기록.
- **Modes** are optional: one `## 모드: <이름>` per kind of writing the user names, each
  starting with a `- 언제:` line. The sections above are the common part; a mode holds
  only what differs.
- Keep it short - common part under about 1,000 characters, each mode under about 500 -
  since every writing skill reads it first.

Tilnote tools missing:

- **Where to connect**: as in [connect.md](../../shared/connect.md); `<연결하는 곳>` below is
  that place.
- **Their writing is pasted here** → draft the memo from it ("Learning from their posts",
  steps 2-4) and show it, ending instead of the save question with:
  > 틸노트를 연결하면(`<연결하는 곳>`) 이 메모를 비공개 노트로 저장해 두고, 이 플러그인을 쓰는 어느 AI 앱에서든 글을 쓸 때 이 문체를 따라요.
- **A rule they state** → follow it in posts in this conversation, say so, and end with:
  > 틸노트를 연결하면(`<연결하는 곳>`) 이 규칙을 '내 문체 메모'에 저장해 두고, 이 플러그인을 쓰는 다른 AI 앱에서 글을 쓸 때도 따라요.
- **Anything needing their notes** → one line that Tilnote isn't connected and where, and
  stop.

## Learning from their posts ("내 문체 기억해줘")

0. **Look for the memo first** and `get_note` it - it may hold rules they stated, which
   are the ones to keep.
1. **Find posts they wrote themselves** - an AI-drafted post teaches your style, not
   theirs, and the list doesn't show the AI mark. `list_notes`, keep published ones
   (newest first), suggest three to five and ask which they wrote on their own. Skip the
   question when they pasted text or named posts (find each by exact title).
2. **Read two or three** with `get_note`. A picked post showing `AI-generated: yes` → say
   so and ask whether it is still their writing. If they name a kind of writing, or the
   memo has modes, you are learning a mode ("Learning a mode"). If the posts clearly split
   into kinds, don't blend them: say so beside the draft and offer two modes.
3. **Draft the memo** from what you can point at in their text:
   - 말투: endings, sentence length, how they open.
   - 자주 쓰는 표현: recurring words and turns.
   - 예시 문장: two or three of their sentences, copied exactly - the best guide.
   - 누구에게 쓰나: only if the posts make it clear; a guess goes under 글에서 짐작한 것,
     asked about in the same message.
   - 절대 안 쓰는 말: from what they say. You may suggest AI phrases their posts never use
     ("알아보겠습니다") under 글에서 짐작한 것 marked (확인 전), and move them on a yes.
   - An existing memo is the starting point: rules they stated stay as they are, the posts
     add around them, a contradiction is asked about - never overwritten silently. Keep
     the 고친 기록 lines.
4. **Show the whole draft and ask**, with today's 고친 기록 line in it ("2026-10-30 내 글
   2편으로 문체 배우기"). When it updates a memo, say above it in one line what is new -
   never mark it inside. Then: "이대로 저장할까요? 고칠 곳이 있으면 말씀해 주세요."
5. **Save on a yes.**
   - Memo exists → one `edit_note` on the sections that change (`replace` with `section`
     and the `revision` from step 0; `append` for added lines; a new `## 모드:`
     `insert_before` the first of 글에서 짐작한 것 / 고친 기록) - or `update_note` with the
     whole memo when most of it changed - plus today's 고친 기록 line. Say what changed.
   - No memo → `create_note` titled `내 문체 메모`, tags `["tilnote-style"]`.

   Give the link and: "이 플러그인과 틸노트를 연결한 어느 AI 앱에서든 글을 쓸 때 이 메모를
   먼저 읽어요. 틸노트에서 직접 고치셔도 돼요."

## Learning a mode

When they name a kind ("블로그 말투는 따로 배워줘", "아까 배운 건 뉴스레터 말투야") - see
[references/memo-format.md](references/memo-format.md), "Modes".

1. **Posts of that kind only**, written by them (found as in step 1). A mode never borrows
   from another kind.
2. **Draft `## 모드: <their word>`**: first a `- 언제:` line in their words (your wording
   is asked about in the save question), then only what those posts show - endings, how
   they open and end, lists, jokes, phrases, one or two `예시:` sentences copied exactly.
3. **Fit it in.** No modes yet and the memo's voice came from another kind → that voice
   becomes a mode too: move its kind-specific lines into `## 모드: <that kind>` and leave
   in the common part only what both share. Modes exist → add the new one; a common line
   the new posts contradict moves into its mode, never just deleted. Rules they stated
   stay put (ask if one now looks kind-specific); 절대 안 쓰는 말 stays common unless they
   say otherwise.
4. **Show the whole memo and ask** as in step 4, saying above it what moved where; save as
   in step 5 with a 고친 기록 line ("2026-11-03 '블로그' 모드 추가 - 내 글 2편").

## Learning as you go

- **They say it** ("앞으로 '~요'로", "'혁신적인' 쓰지 마") → that is the confirmation. Find
  and `get_note` the memo, then one `edit_note`: the rule into its section (`append`, or
  `replace` with `find` on the line it changes) and a dated 고친 기록 line. Reply quoting
  the saved line, with the link. No memo yet → create it with just this.
- **They correct the same thing twice** while you write → ask once ("앞으로도 이렇게
  할까요? '내 문체 메모'에 적어 둘게요."). Write only on a yes - never silently.
- **A rule for one kind** → into the mode by that name or whose `언제:` fits; none → the
  common part, unless they said it's only for that kind - then a new mode with this line
  and a `언제:` line in their words.
- **A rule that contradicts the memo** → replace the old line (in that mode only, for a
  mode rule) and say which changed.

## Showing and changing

- "내 문체 메모 보여줘" → show it as is, with the link. "블로그 모드 보여줘" → the common
  part and that mode.
- "○○ 빼줘" → edit that line (`find`); "뉴스레터 모드 빼줘" → `delete` with `section: "모드:
  뉴스레터"` and the revision; the rest stays.
- "메모 지워줘" → ask: empty it, or delete the note (`delete_note` with `confirm: true`
  only when clearly wanted).

## Rules

- **Their words, not yours.** Example sentences are copied, never written for them.
- **Only what they wrote or said.** Guesses stay in 글에서 짐작한 것 until confirmed.
- **Modes are theirs too** - named by them; offer a split, never make one on a guess.
- **Nothing private** - skip example sentences with colleagues', companies' or clients'
  names.
- A guide, not a cage: "이번 글은 반말로" is for that post only, unless they say "앞으로도".
