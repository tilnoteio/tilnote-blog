---
name: start
description: Shows a new user around the Tilnote Blog plugin and starts their first real step with them. Checks that Tilnote is connected, looks at where their account stands - published posts, the "내 문체 메모" note, the "내 뉴스 토픽" note, recent idea notes, books - then shows in one short message what they can ask for, with a sentence to say for each, and recommends one first step that fits them. Saves nothing itself. Use when the user asks how to use this plugin or doesn't know where to begin - "처음인데 뭐부터 해?", "틸노트 블로그 어떻게 써?", "이거 뭐 할 수 있어?", "사용법 알려줘", "튜토리얼", "시작하기", how do I use this, getting started, what can you do, "where do I start?", "I just installed this plugin". Not when the request already names a task ("로컬 LLM에 대해 블로그 글 써 보고 싶어", "뉴스 돌려줘", "내 문체 기억해줘") - that skill runs directly. Not for how-to questions about the Tilnote website's own screens.
---

# Getting started (시작하기)

A plugin has no screen - just a chat box that doesn't say what to type. This skill is the
user's first few minutes: check the connection, look at where their account stands, show
what they can ask for in sentences they can copy, and start one real thing. It saves
nothing itself.

Speak in the user's language; the Korean below is an example to give in it, and the
sentences to say are the user's language's own (English ones in
[references/features.md](references/features.md)). Titles go in double quotes, never 「」
or 《》.

## 1. Connection

Tilnote tools missing → the plugin is installed but Tilnote isn't signed in. Say so in one
line with where to sign in ([connect.md](../../shared/connect.md)), then show the overview
without the account line or a first step, and stop.

## 2. Look (read-only, one round, together if your app allows)

1. `list_notes` with `limit: 50` - published ones and idea notes (`tilnote-idea`).
2. `get_note_stats` with `days: 365`, `limit: 1` - `publishedPostsAllTime` (all time) and
   `totals.publishedPosts` (last year); catches posts beyond the newest 50.
3. `search_notes` with `tags: ["tilnote-style"]` - their `내 문체 메모`?
4. `search_notes` with `tags: ["tilnote-news-topics"]` - their `내 뉴스 토픽`?
5. `list_books`, and `search_notes` with `tags: ["tilnote-book-toc"]` - books made here.

If a 목차 note turned up, read the most recently updated one once with `get_note_blocks`
(not `get_note`, which some apps open in a viewer): the first `⬜` 상태 line is the chapter
to offer (continue once with `fromBlock` if needed). Stop there - a welcome, not an audit.

## 3. The overview - one message

1. One line on what this is, one on where they stand, only from what the tools returned
   ("올린 글 40편 (최근 1년 12편)"). Name what's missing only for the memo and news topics;
   an empty account is "지금 계정: 아직 비어 있어요".
2. What they can ask for - seven lines in three groups, each a name, a sentence to say as
   is, and what happens; then what stays private.
3. One first step with its reason, up to two things to continue, and one question.

```text
틸노트 블로그는 대화로 글을 쓰고 내 틸노트 블로그에 올리는 도구예요. 버튼은 없고, 아래처럼 말하면 돼요.
지금 계정: 올린 글 40편 (최근 1년 12편) · 문체 메모 없음 · 뉴스 토픽 없음 · 책 1권

쓰기
- 함께 쓰기: "○○에 대해 블로그 글 써 보고 싶어" - 주제를 알아보고 초안부터 쓴 뒤(내 생각·겪은 일 글은 짧은 질문 몇 개 먼저), 경험·생각을 말하면 글에 넣어요
- 내 문체 메모: "내 문체 기억해줘" - 내 말투를 메모로 남기고, 글을 쓸 때마다 먼저 읽어요

올린 뒤
- 글 업그레이드: "이 글 업그레이드해줘" - 달라진 걸 알려 주고, 새 자료·내 경험을 더해 글을 키워요. 되돌릴 수 있어요
- 소셜 공유: "스레드용으로 바꿔줘" - SNS마다 맞는 문구와 공유 창 링크
- 다음 글 찾기: "다음에 뭐 쓰지?" - 내 글 반응을 보고 다음 글 후보 2~3개

꾸준히
- 뉴스 리더: "관심 토픽 등록해줘" - 등록해 두면 "뉴스 돌려줘"로 내 토픽 소식과 글 아이디어를 받아요
- 책 만들기: "○○ 책 만들어줘" - 목차를 먼저 짜고, 장은 볼 때 한 장씩 써요

초안·메모·브리핑은 모두 비공개 노트로 남고, "올려"라고 할 때만 공개돼요. SNS에 대신 올리지는 않아요.

처음엔 "다음에 뭐 쓰지?"부터 권해요. 올린 글과 노트를 보고 후보를 골라 드리고, 하나 고르면 바로 초안을 써요.
이어서 할 것: "AI와 함께 쓰는 블로그" 1장이 아직 안 써졌어요 → "다음 장"

이걸로 시작해 볼까요? 다른 줄을 골라도 돼요.
```

Sentences that fit where they stand:

| They have | Say instead |
|---|---|
| `내 문체 메모` | 내 문체 메모: "앞으로 '~요'로 써줘" - 메모에 규칙을 더해요 |
| `내 뉴스 토픽` | 뉴스 리더: "뉴스 돌려줘" |
| A 목차 note | 책 만들기: "내 책 보여줘" |
| A 목차 note with a `⬜` chapter | in "이어서 할 것": the book, its first `⬜` chapter → "다음 장" |
| An idea note | in "이어서 할 것": its title → "<topic> 글 아이디어 이어서" |
| No published post (`publishedPostsAllTime` 0) | 글 업그레이드: "이 글 다듬어줘"; 소셜 공유 and 다음 글 찾기 get "(글을 올린 뒤에)" |

## 4. The first step - one, not a menu

- No published post → a first post: ask what they learned, tried or fixed this week ("이번
  주에 배운 거나 해 본 것 하나만 알려 주세요" is then the closing question).
- Published posts → "다음에 뭐 쓰지?" - candidates from their own posts and notes, and
  picking one starts the draft.

Never recommend "내 문체 기억해줘" first: published posts are often AI-drafted, and a memo
learned from them teaches the AI's voice back to it.

## 5. When they answer

- Yes, a line, or a sentence → start that skill's flow at once; don't show the overview
  again or make them retype.
- A topic for the first post → write-post.
- A question about one feature → three or four lines from
  [references/features.md](references/features.md), then ask whether to try it.
- "나중에 할게" → one line: they can ask "처음인데 뭐부터 해?" any time.

If the next skill isn't available, carry on the same way: private drafts with no questions
in them, no invented experience, a memo shown before saving, publishing only on a clear yes.

## Don'ts

- Write nothing here (no create, update, edit, append, publish or book calls).
- One screen; details only when asked. No bold around a quoted sentence (many apps then
  show the asterisks next to a Korean particle). Say 글 아이디어, never 글감.
- Only what this plugin does: no social posting, email or runs on its own; don't explain the
  Tilnote website's buttons. Account facts only from the tools; views belong to next-post.
- Skill names aren't needed; give slash forms only if they ask for commands.
