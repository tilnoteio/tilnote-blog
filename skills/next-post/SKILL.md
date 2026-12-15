---
name: next-post
description: Shows how the user's Tilnote blog posts are doing and suggests what to write next - 2-3 candidates, each with a one-line reason drawn from what readers responded to, private notes and idea notes not yet published, and their latest news briefings saved in Tilnote - plus published posts whose facts may be out of date. Use when the user asks about their own blog - "내 글 조회수 어때", "반응 좋은 글 뭐야", "블로그에 다음에 뭐 쓰지", "블로그 글 아이디어 추천해줘", "블로그 주제 뭐가 좋을까", "블로그 점검해줘", "손볼 글 있어?", "how is my blog doing", "what should I write next", "any posts I should fix?". Not for topic ideas unrelated to their blog (a school essay, a report, a talk). Once a candidate is chosen, the post itself is written with write-post; a post worth fixing is upgraded with upgrade-post.
---

# What to write next (다음 글 찾기)

Generic topic lists are free anywhere. What only Tilnote can show is the user's own
material: which posts people read, what they started and never finished, and what turned
up in their news briefings. Every suggestion points at one of those - the reason is the
product, the title is the garnish.

Speak in the user's language; Korean lines below are examples to say in it.

## 1. Gather (read-only)

1. Tilnote tools missing:
   - **Where to connect**: as in [connect.md](../../shared/connect.md); `<연결하는 곳>` below
     is that place.
   - About their posts (views, what to fix) → one line that it isn't connected and where,
     and stop.
   - A topic question ("블로그 주제 뭐가 좋을까") → a few ideas from what the conversation
     shows, with no claims about their posts or numbers, ending with:
     > 틸노트를 연결하면(`<연결하는 곳>`) 올린 글의 반응과 써 두다 만 노트를 보고 다음 글을 골라 드릴 수 있어요.
2. The memo ([memo.md](../../shared/memo.md)) - who they write for shapes which ideas fit;
   each mode's `언제:` line is a kind of post they write.
3. **Readers:** `get_note_stats` with `allTime: true`, `limit: 10`. Views and likes are
   **lifetime totals per post** - never "지난 7일 조회수". If it times out, once more with
   `days: 365`, `limit: 10`: that answer holds only posts published in the last year;
   `publishedPostsAllTime` minus `totals.publishedPosts` is how many it leaves out.
4. **Private notes:** `list_notes` with `published: false`, `limit: 50`, paging while
   `hasMore`, up to 4 pages. Skip working notes (tagged `tilnote-style`,
   `tilnote-news-topics`, `tilnote-share`, `tilnote-news`) and a book's notes (tagged
   `tilnote-book-toc`, or its other tag) - written for a book, not as blog drafts.
5. **Idea notes:** `search_notes` with `tags: ["tilnote-idea"]`; `get_note` the two or
   three most promising - "어디까지 했나" says how close each is.
6. **News briefings:** from the `list_notes` pages, notes tagged `tilnote-news`; `get_note`
   the newest one or two from the last week (by title date - never via `search_notes`,
   which ranks by relevance). None → skip silently.

Stop there.

## 2. Candidates: two or three

A title someone would search for, and one line of why, pointing at the data - from
different sources where you can:

| Source | Reason line, e.g. |
|---|---|
| A post readers liked | "[Next.js 도커 환경 변수 글](<publicUrl>)이 누적 조회 1위(820) → 같은 독자가 찾을 '도커 배포 체크리스트'" |
| A private note almost ready | "비공개 노트 '회의록 요약 프롬프트'가 거의 글 한 편 분량이에요" |
| An idea note | "[글 아이디어] 로컬 LLM - 해 보기만 남았어요. 해 보시면 바로 후기가 돼요" |
| A news briefing item | "10월 31일 뉴스 브리핑의 MCP 소식 - 지난번 MCP 글과 이어져요" |

- Published posts are linked by their public address (the `url` from `get_note_stats`);
  private notes are named, never linked as public.
- Fit their memo's reader and topics; when the most-read post's audience differs, offer at
  most one candidate from it and say whose reader it fits.
- Don't invent demand ("요즘 검색이 늘고 있어요") the data doesn't show.

## 3. Posts worth fixing (손볼 글)

Worth fixing = a fact in it may have moved (a price, version, limit, a "최신" thing). A
missing summary or cover is not a reason - upgrade-post fills those.

- **Every run:** among the top three, a post over about a year old whose title names a
  version, price, year or "최신" - `get_note` it and list it only if a sentence states such
  a fact. Usually none; then no section.
- **The check-up**, only when asked ("블로그 점검해줘", "손볼 글 있어?"): `get_note` up to
  five of the top 10 over about six months old whose titles name versions, prices, tools,
  "정리" or "최신". If you can search, say what the fact is now, with a source. Nothing
  found → one line.

Up to three posts, one line each naming the sentence. Fixing is upgrade-post's job.

## 4. Report

```text
올린 글 17편, 누적 조회 3,400 (조회수는 글마다 올린 뒤부터 쌓인 합계라 오래된 글이 유리해요)
그중 가장 많이 읽힌 글: [Next.js 도커 환경 변수](<publicUrl>) 820

다음 글 후보
1. 도커 배포 전 확인할 환경 변수 체크리스트 - 1위 글을 읽은 사람이 다음에 찾을 글이에요
2. 맥북 에어 8GB로 로컬 LLM 돌려 본 후기 - [글 아이디어] 노트에서 해 보기만 남았어요
3. MCP 원격 서버 인증, 무엇이 바뀌었나 - 10월 31일 뉴스 브리핑 소식, 지난 MCP 글과 이어져요

손볼 글
- [Next.js 도커 환경 변수](<publicUrl>) - 작년 1월 글인데 "Next.js 14가 최신"이라는 문장이 있어서 지금과 다를 수 있어요

어느 걸로 써 볼까요?
```

One question at the end (after a check-up only: "어느 글부터 고쳐 볼까요?"). The numbers
line covers every published post; after the `days: 365` fallback it starts "최근 1년 사이
올린 글" and says how many older posts it leaves out - never a year's totals as the whole
blog. No published posts → skip the numbers. Nothing at all → ask what they worked on or
learned this week.

## 5. When they choose

A new topic or news item → write-post drafts it; a private or idea note → write-post
continues from it; a post to fix → upgrade-post, with the sentence you found. If those
skills aren't available, work the way they do: look it up (or ask up to three questions
for their own view or story), save a private draft with no questions inside, put in what
they add, publish only on a clear yes, and show changes before touching a live post.

## Don'ts

- Never phrase lifetime totals as a period ("이번 주 조회수"); a post's age is fine context.
- Views are page views, not people: "조회 1,240", never "1,240명이 읽은".
- One or two lines of numbers, then the ideas - no dashboard.
- Write nothing here; writing starts once they choose.
