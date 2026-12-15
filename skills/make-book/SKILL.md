---
name: make-book
description: Makes a Tilnote book the user wants to read, table of contents first. From a topic, researches how it is usually taught and ordered - official guides, syllabi, well-regarded books' contents, recent changes, where learners get stuck - and the user's Tilnote notes, then drafts a table of contents for their level and goal. On a yes, creates a private Tilnote book whose first page is a contents note with every chapter's plan; a chapter is written when the user picks it and goes into the book at its place. Use when the user says "make me a book on X", "I want to learn X from a book", "○○ 책 만들어줘", "○○ 책으로 공부하고 싶어", "책 목차 짜줘", "이 노트들로 책 만들어줘", or about their Tilnote books "show me my books", "내 책 보여줘", "Git 책 목차 보여줘", "show me chapter 3", "3장 보여줘", "next chapter", "다음 장", "책 이어서 읽자", "남은 장 다 써줘", "목차에 장 하나 추가해줘", "책 제목 바꿔줘". Not for recommending published books ("파이썬 책 추천해줘", "recommend a Python book") or a quick question about a topic - answer those normally. Not for a blog post or a series of posts.
---

# Make a book (책 만들기)

The user names a subject. You research how it is usually taught and ordered, look at what
they already wrote in Tilnote, and draft a table of contents for their level and goal -
the main work here, since it decides what the book can be.

On their yes you make two private things:

- **The 목차 노트** `"<책 제목>" 목차`, tagged `tilnote-book-toc`: every chapter's plan and
  status. It is the book's memory - any AI app with this plugin finds it by that tag - and
  its first page. Publishing the book on the web leaves it unchecked unless they tick it.
- **The book**: after the 목차 page, the written chapters in 목차 order.

No empty pages. A chapter is written when the user asks to see it ("3장 보여줘") and goes
in at its place right away: chapter 5 before 3 and 4 makes the book 목차, 1, 2, 5. Chapter
numbers live in the 목차 노트; the book's page list shows only titles.

Speak in the user's language; Korean lines below are examples to say in it. A user who
doesn't write in Korean gets a 목차 노트 with English labels ("In English" in
[references/toc-note.md](references/toc-note.md)), chapters measured in words, and
[english-ai-tells.md](../../shared/english-ai-tells.md). Dates are the user's local date.
Book and chapter titles go in double quotes ("Git, 명령어 너머"), single quotes inside a
quoted sentence - never 《》 or 「」.

**Private notes shape the book; they don't go into it.** The book can be published with
its chapters. So read any note to judge the reader's level, questions and angle, and name
it in a chapter's plan (the 목차 노트 stays private), but a chapter's text takes material
only from published notes, linked by their `publicUrl`. From a private note: no fact,
sentence, number, name or link. When the user asks to include private notes ("비공개
노트도 넣어줘", or the notes given for "이 노트들로 책 만들어줘"), the 목차 노트 gets the
line `- 비공개 노트: 장에 써도 돼요` (`insert_after` the `함께 쓰는 예제` line when asked
later), and chapters may then use them as [private.md](../../shared/private.md) allows,
still without links.

## Before anything else

1. Tilnote tools missing:
   - **Where to connect**: as in [connect.md](../../shared/connect.md); `<연결하는 곳>` below
     is that place.
   - Only wants to study a subject ("○○ 책으로 공부하고 싶어") → recommend books normally,
     ending with:
     > 틸노트를 연결하면(`<연결하는 곳>`) 수준에 맞춘 책을 만들어 드릴 수 있어요.
   - A new book or its contents → draft the contents in the chat ("Drafting", steps 2-5,
     no notes or tags), ending instead of "이대로 책을 만들까요?" with:
     > 틸노트를 연결하면(`<연결하는 곳>`) 이 목차로 비공개 책을 만들고, 읽고 싶은 장을 그때그때 써서 넣어 드려요.

     Later changes are made in the chat; don't repeat the line.
   - Anything else (their books, a chapter, a change) → one line that it isn't connected
     and where to connect it, and stop.
2. Pick the part:

| The user says | Go to |
|---|---|
| "쿠버네티스 책 만들어줘", "○○ 책 목차 짜줘", "이 노트들로 책 만들어줘" | Drafting |
| "○○ 책으로 공부하고 싶어" - neither making one nor Tilnote mentioned | Ask once: "읽을 만한 책을 추천해 드릴까요, 아니면 수준에 맞춘 책을 틸노트에 만들어 드릴까요?" - with the level choice in the same message when it changes the book ("만든다면 ① 처음 배우는 입문서 ② 실무에 바로 쓰는 책 중 어느 쪽인지도 알려 주세요"). Recommend → answer normally; make → Drafting |
| After a draft: "좋아, 이대로 만들어줘", "5장이랑 6장만 바꿔서 만들어줘" | Making the book |
| After a draft of chapters to add to an existing book: "좋아", "추가해줘" | Changing the 목차 → continuing a book (never `create_book`) |
| "내 책 보여줘", "Git 책 목차 보여줘", "책 어디까지 썼지?" | Browsing |
| "3장 보여줘", "다음 장", "Git 책 이어서 읽자" | Showing a chapter |
| "남은 장 다 써줘" | Writing several chapters |
| While reading: "이 부분 이해 안 돼", "예시 하나 더" | Questions while reading |
| "장 하나 추가해줘", "4장은 빼줘", "3장 내용 바꿔줘", "순서 바꿔줘" | Changing the 목차 |
| "책 제목 바꿔줘", "책 소개 바꿔줘" | `update_book` with the book's id (end of the 목차 노트's `책:` address, or `list_books`) and only `title` or `description` (as in Making, step 4); suggest text they didn't give and change it on a yes. A new title also renames the 목차 노트 (`edit_note` with `title`, and `replace` the old title in its `> [!NOTE]` line); the tag stays. On a published book the change is public at once - say so |

## Drafting the table of contents

Read [references/toc-research.md](references/toc-research.md) first. In short:

1. **Look in Tilnote first.** The books made here (`search_notes` with `tags:
   ["tilnote-book-toc"]`) and `list_books` (first page only).
   - A book on the same subject with a 목차 노트 → ask whether to continue it or make a new
     one. To continue: say where it stands and offer the first `⬜` chapter; draft new
     chapters only for what its 목차 doesn't cover, in its brief and style, each with where
     it goes ("4장 다음"), and ask `이 장들을 "…" 목차에 더할까요?`. If you already asked the
     recommend-or-make question, don't ask again: draft the new book with one line on top:
     `이미 "…" 책이 있어요. 그 책을 이어 읽으시려면 "'…' 이어서 읽자"라고 해 주세요.`
   - Without a 목차 노트 the book can't be continued here; mention it and use its pages as
     material. Either way an existing book doesn't steer or shrink the new draft.
   - `search_notes` with two or three wordings of the subject: what they know and care
     about, and notes a chapter can build on.
2. **Pin the brief** - topic, reader, what they want to be able to do after, length,
   language - from the request and notes. Ask one short question only when level or goal
   is missing and two readings give very different books ("파이썬 책" - first program, or
   data work?); the recommend-or-make question was that question. Otherwise state your
   assumptions in the draft.
3. **Map the subject on the web** if you can search: usual structure, recent changes,
   where learners get stuck. Open what you rely on; search as in
   [private.md](../../shared/private.md). Can't search → say once the draft is from what
   you know and recent changes weren't checked.
4. **Build it**: the core most sources share, chosen and ordered for this reader. Never
   copy one source's contents. The book's tag (the title without punctuation) must be new
   - not another book's or a tag already on their notes (check the tags step 1 returned,
   then one `search_notes` with `tags` set to it). A second book on a subject gets its own
   title ("Git, 명령어 너머 - 실무편").
5. **Show the draft** in one message, shaped as in the reference, and ask: "이대로 책을
   만들까요? 빼거나 더할 장, 순서, 깊이를 말씀해 주세요. 전체 방향이 다르면 그것도 말씀해
   주세요."

Nothing is created while drafting. Show what changed after feedback; the whole draft again
only after big changes. A new direction is a new draft.

## Making the book

On a clear yes (small changes with it are still a yes - apply and name them).

1. **Settle the plans.** Every chapter gets the plan in
   [references/toc-note.md](references/toc-note.md), written from the approved lines and
   the sources behind the draft - no new questions or searches. After a reorder, check 먼저
   읽을 장: no chapter may need a later one; report how you handled a conflict.
2. **The tag** is the title without punctuation, at most 50 characters (`Git 명령어
   너머`). The 목차 노트 and every chapter carry it. Later conversations take it from the 목차
   노트's tags, never from the title (the book may be renamed).
3. **Make it once.** `list_books`: reuse a book this conversation made. If another book or
   note already has the tag (redo the check if the title changed), add a distinguishing
   word to the title and say so.
4. `create_book` with the title and a `description` of at most 500 characters - the
   promise and who it is for, written as a public blurb, nothing private. The book is
   private.
5. **The 목차 노트**: `create_note` titled `"<책 제목>" 목차`, tags `["<책 태그>",
   "tilnote-book-toc"]`, `aiGenerated: true`, shaped as in the reference, starting with
   the `책:` line holding the `url` `create_book` returned; every chapter `⬜ 아직 안 씀`.
6. `add_page_to_book` with the 목차 노트 - the first page.
7. **Write no chapter yet**, and make no other notes or pages.
8. **Report** in a few lines:

```
"쿠버네티스, 도커 다음 단계" 책을 만들었어요. 비공개예요.
- 책: <책 url>
- 목차: <url>

지금 책에는 목차 한 페이지만 있어요. 장마다 다룰 내용을 거기 적어 두었어요.
"1장 보여줘"라고 하시면 그때 1장을 써서 책에 넣어요. 순서대로 읽지 않아도 돼요.

1장부터 볼까요?
```

## Browsing books

Nothing is written here.

1. **The books.** `search_notes` with `tags: ["tilnote-book-toc"]`, `limit: 50`, and
   `list_books`. Sort the 목차 노트 by `updatedAt`, newest first. A book whose address is
   in no 목차 노트's `책:` line was made on the web and can't be continued here.
   - None → no book made here yet; offer to make one.
   - One, or they named one → its contents (step 2).
   - Several → up to five, one line each, then the first book's contents:
     `1. "Git, 명령어 너머" — 8장 중 3장 씀 · 다음: 3장 "브랜치는 이름표일 뿐이다"`
   - Web-made books get one line: `웹에서 만든 책 "여행 기록"은 목차 노트가 없어서 여기서
     장을 쓰지는 않아요.`
2. **A book's contents.** Find it ("Find the book", steps 1-4), then one line per chapter:
   number, title, `✅` or `아직 안 씀`. Plans only on "자세히". With several books, end with
   how to see another's ("다른 책 목차는 책 이름을 말씀해 주세요").

```
"Git, 명령어 너머" 목차예요. 8장 중 3장을 썼어요.
- 책: <책 url>
- 목차 노트(장마다 계획): <url>

1. 커밋은 스냅샷이다 ✅
2. 스테이징 영역은 왜 있을까 ✅
3. 브랜치는 이름표일 뿐이다 — 아직 안 씀
…

읽고 싶은 장을 번호나 제목으로 말씀해 주세요. 쓴 장은 바로 보여 드리고, 안 쓴 장은
그때 써서 책에 넣어요.
```

3. Their pick goes to "Showing a chapter", or back to step 2 for another book.

## Showing a chapter

### Find the book and the 목차 노트

1. A book made or opened in this conversation → use it.
2. Otherwise `search_notes` with `tags: ["tilnote-book-toc"]` and take the 목차 노트 whose
   title matches their words (a loose name is fine when only one matches; ask if two
   could). None matches → `list_books`: if a matching book's first page (`get_book`) is a
   목차 노트, the book was renamed on the web - use it and offer once to rename the note.
   `get_note` the 목차 노트: its `책:` line gives the book, its other tag is the book's tag.
3. A book with no 목차 노트 → "이 책은 목차 노트 없이 만든 책이라 여기서 장을 이어 쓸 수
   없어요," and offer a new book that uses its pages as material.
4. **Check the book against the 목차** when it wasn't made here, or the user says they
   changed it in the editor: `get_book` with the id at the end of the `책:` address. A
   chapter's pageId is the `pages=` value in its 읽기 link. The pages should be the 목차
   노트, then exactly the `✅` chapters in 목차 order.
   - 목차 노트 missing → they may have removed it; offer once to put it back first
     (`add_page_to_book`, `position: 1`), and count positions without it until then.
   - A page titled exactly like a `⬜` chapter, carrying the book's tag (a run that stopped
     early) → mark it `✅` with its `url`, its `createdAt` date, and its terms.
   - Written chapters reordered or retitled on the web → the book wins: match the 목차,
     keep each `⬜` chapter after the one it followed, renumber, say what changed.
   - A `✅` chapter missing from the book → ask: move it to `## 뺀 장`, or put it back.
   - Any other page → say what it is and ask: take it out (`remove_page_from_book`; the
     note stays) or add it to the 목차 as `✅` at its place. Add nothing until sorted.

   Save fixes with one `edit_note` on the 목차 노트, then "Fix chapter references".
5. Map their words to a chapter: "3장" or a title → that one (a page number counted in the
   book's list is not a chapter number - find that page in `get_book` and take its title;
   ask if unclear). "다음 장", "이어서" → the chapter the last reply offered; else the one
   after the last shown here; in a new conversation, the first `⬜`. A chapter under `##
   뺀 장` → say it was taken out, give its link, ask before doing anything.

### If the chapter is already written

`get_note` it and reply - don't rewrite it. Three lines from its own sections:

```
2장 "스테이징 영역은 왜 있을까"는 10월 27일에 써 둔 장이에요.
<url>

- 작업 폴더·스테이징·저장소 세 곳
- 바꾼 것 중 일부만 골라 담기
- 지금 상태를 읽는 법

다음 3장 "브랜치는 이름표일 뿐이다"는 아직 안 썼어요. "다음"이라고 하시면 써요.
```

Rewrite only if asked, after saying the text will be replaced (Tilnote keeps the earlier
version for 30 days); then `update_note` its `content`.

### If it is `⬜`, write it

Say one line first ("3장을 쓰고 있어요. 1~2분 걸려요."), then follow
[references/page-writing.md](references/page-writing.md):

1. **Guard against a double:** `search_notes` with the chapter title and the book's tag.
   A note with exactly that title and tag → it is written (its `url`, its `createdAt`
   date); go to step 5.
2. Read its plan, the top of the 목차 노트, and the written chapters around it.
3. Look up what moves (versions, commands, numbers, dates, rules) if you can search; open
   what you cite. Check their notes for the key points.
4. Write it in the reference's shape, about 10 minutes of reading; `create_note` titled
   with the chapter title only, with the book's tag and `aiGenerated: true`.
5. **Put it in the book** (below).
6. **Update the 목차 노트** with one `edit_note`: its 상태 line `✅` and its new terms
   ([references/toc-note.md](references/toc-note.md)). If that fails, say so; the chapter is
   saved and in the book.
7. Reply (below).

### Put it in the book

`add_page_to_book` with `position` = 1 for the 목차 page + one per `✅` chapter before it in
the 목차 + 1. Chapter 5 with 1 and 2 written: 1 + 2 + 1 = 4. Leave out the 1 when the 목차
page isn't in the book. Positions count from the book as it is - check it first if not
done this conversation. If the result's place differs from yours, `get_book` and check.

A published book (`get_book` says `publish: true`, or the result has a `publicUrl`): the
chapter goes in private and readers don't see it yet. Say `책이 공개돼 있어서 이 장은 아직
독자에게 안 보여요. 웹에서 책 공개 창을 열고 이 장을 체크하면 보여요.` and don't
`publish_note` it. Chapters go into the book this way only.

### Replying about a chapter

Give the links the tools returned; don't paste the chapter (on "여기서 보여줘", show it in
full). End with what's next: the next chapter to read if written, the first `⬜` as next
to write.

```
3장 "Pod 하나로 시작하기"를 써서 책에 넣었어요.
<url>

- 컨테이너 대신 Pod를 띄우는 이유
- 명령 한 줄과 YAML 파일로 띄우기의 차이
- Pod가 죽으면 다시 안 살아난다는 것 (→ 4장)

다음은 4장 "죽어도 다시 살아나는 앱"이에요. "다음"이라고 하시면 이어서 쓸게요.
```

Chapters before it unwritten → say where it sits and how to fill the gap ("3·4장은 아직
안 써서, 책에서는 "스테이징 영역은 왜 있을까" 바로 다음에 있어요. 3·4장은 쓰면 그 사이에
들어가요."). Next chapter already written → point to it with its link, and to the first
`⬜` by number.

A chapter that builds on unwritten ones is still written: its opening explains the idea it
assumes in a sentence or two, worded to read naturally once those chapters exist
(`브랜치는 커밋에 붙은 이름표이고, HEAD는 지금 내가 선 자리를 가리켜요. 자세한 건 "브랜치는
이름표일 뿐이다"에서 다뤄요.`). Never notes about how the book is being made ("먼저 쓴
장이라"). Don't write the others unasked.

## Writing several chapters

"남은 장 다 써줘": the `⬜` chapters in order, each through the steps above, one progress
line after each. After four in one conversation, stop, say where, and that "'<책 제목>' 남은
장 이어서 써줘" in a new conversation picks up from the 목차 노트.

## Questions while reading

Answer in the chat for the reader the 목차 노트 describes. If it fills a real gap, offer
once: "이 설명을 3장에 덧붙일까요?" On a yes, one `edit_note` inserting a short `### 더
알아보기: <질문>` section - `insert_before` with `section` set to the chapter's recap
heading (`"정리"` / `"Recap"`), or `append` when it has none. Never rewrite the rest.

## Changing the table of contents

Order of work: find the book and the 목차 노트 (steps 1-5 - checks the book before using a
number the user says); the book calls the change needs; "Fix chapter references"; then one
`edit_note` on the 목차 노트 ([references/toc-note.md](references/toc-note.md), "Updating
it"). Keep it numbered 1, 2, 3 … and check 먼저 읽을 장 again.

- **`⬜` chapters** - add, remove, rename, reorder, re-plan freely; the book doesn't change.
- **Moving `✅` chapters** - `add_page_to_book` with the pageId and the `position` it should
  end at, counted in the new order; several → walk the new 목차 from the top (skip ones in
  place), then `get_book` to check.
- **Renaming a `✅` chapter** - `edit_note` with `title` and `operations: []`, then
  `add_page_to_book` with no `position` to refresh the book's copy of the title.
- **Changing what a `✅` chapter covers** is a rewrite: say the text will be replaced
  (kept 30 days). On a yes, update the plan, rewrite it ([references/page-writing.md](references/page-writing.md)),
  `update_note` its `content`, and replace its terms. On a no, the plan stays as is.
- **Removing a chapter:** confirm first; if in the book, `remove_page_from_book` (the note
  stays; delete only if asked). Move its line to `## 뺀 장` and renumber.
- **Continuing a book** (after `이 장들을 "…" 목차에 더할까요?` got a yes): add only the
  new chapters as `⬜` where the draft placed them. Never `create_book`.

**Fix chapter references** after any change that adds, renumbers, removes, renames or
moves chapters (yours or theirs on the web). For each `✅` chapter whose next chapter
changed, or that names a changed chapter: `get_note`, then one `edit_note` fixing only
those lines by `find` - the closing `다음 장 "…"` line, a new last chapter's ending, a
former last chapter's what-to-read-next line, a quoted title (older chapters may use 「」;
write the fix in double quotes). A new closing line is one sentence from the next
chapter's `한 줄`. Fix the `(N장)` in 지금까지 나온 용어 too (a removed chapter's terms say
`(뺀 장)`). Name the fixed chapters in the report.

## When a tool refuses

| Error | What to do |
|---|---|
| `Book not found` / `Note not found` | `list_books` / `search_notes` again; it may be deleted. Say so |
| `was not found` / `no longer matches` / `The note changed since you read it` / `matches only the start of the heading` | The note changed meanwhile: `get_note` again and redo once with the new `revision`. Already there → don't resend |
| Write scope missing | They reconnect Tilnote and allow write access |
| Anything else | Say what failed in one line; what was saved stays saved |

## Don't

- Create anything before a yes to a table of contents, or make empty or placeholder pages.
- Copy a book's or course's contents, chapter titles or wording - learn from sources, then
  write your own.
- Write a chapter they didn't ask to see, or overwrite a written one without asking.
- Add a chapter to the book except at its place.
- Invent sources, numbers, quotes or first-person experiences.
- Publish the book or its pages, even when a tool result says a chapter needs
  `publish_note` - the user publishes on the web.
