---
name: share-post
description: Turns a published Tilnote post into ready-to-paste versions for social networks - Threads, X, LinkedIn, Facebook, Bluesky, KakaoTalk, Band, Naver Blog and Instagram - each in that network's shape and length, with a tracked link and a share link that opens the network's post window already filled in where the network allows it. Uses only facts from the post, in the user's own voice, and never posts on the user's behalf. Can also draw a card image. Use when the user wants to share one of their blog posts - "turn this post into a Threads post", "write a LinkedIn post for my blog post", "이 글 스레드에 올릴 글로 바꿔줘", "올린 글 링크드인용으로 써줘", "카톡방에 올릴 글 소개 써줘", "이 글로 인스타 카드뉴스 만들어줘", "이 글 SNS 홍보 문구", "블로그 글 공유 문구 만들어줘", "올린 글 트위터용으로" - or says yes to an offer of social posts after publishing. Not for writing or editing the blog post itself, and not for captions or promotion of a product, shop, event or anything that is not one of the user's Tilnote posts.
---

# Share a post (소셜 공유)

This skill writes the version each network needs - a Threads thread, a two-line X post, a
KakaoTalk message - from a post that is already public, and hands the user a link that
opens each network with the text in place. **The user posts it.** No tool posts for them,
so never say you posted anything.

Speak in the user's language; Korean lines below are examples to say in it.

## 1. Find the post

1. Promoting something that isn't one of their posts (a shop, an event, a photo caption)
   → not this skill: help in the chat without Tilnote. Tilnote tools missing:
   - **Where to connect**: as in [connect.md](../../shared/connect.md); `<연결하는 곳>` below
     is that place.
   - The post is here (pasted, or a public address you can open) → write the versions
     from it (steps 2, 3, 5): voice from the post, lengths counted yourself against
     [references/networks.md](references/networks.md), the post's own address only where
     a version takes a link, no window links. End with:
     > 틸노트를 연결하면(`<연결하는 곳>`) 글자 수는 틸노트가 재고, 글이 채워진 채 열리는 공유 링크와 어디서 독자가 왔는지 보이는 링크도 만들어 드려요.
   - Otherwise (a post named by title or time, or a private one) → one line that Tilnote
     isn't connected and where, and stop.
2. The post just published here (its `pageId`), or the one they name: `search_notes` with
   their words and `published: true`; for "어제 올린", "방금", `list_notes` with
   `published: true`. Private notes only when no published post fits, skipping working
   notes (tagged `tilnote-share`, `tilnote-news`, `tilnote-news-topics`, `tilnote-style`,
   `tilnote-idea`, `tilnote-book-toc`) and book chapters unless named. Several fit → ask.
3. `get_note` it - every line you write comes from it.
4. **It must be published.** If not: "이 글은 아직 비공개라 링크를 열 수 없어요. 먼저
   공개할까요?" - in the same message the summary and tags you'd pass, and anything the
   private-details check in [private.md](../../shared/private.md) finds (where and what
   kind, never the value; they decide). After the yes: no cover (`Cover: none`) and no
   photo of their own → draw one ([cover.md](../../shared/cover.md)) without asking; then
   `publish_note` with `pageId`, `summary`, `tags`, `thumbnailUrl`. Publishing fails
   (permission, too short, daily limit, publish check) → say why and stop.
5. Find and follow the memo ([memo.md](../../shared/memo.md)); with modes, prefer one whose
   `언제:` line is about social posts, otherwise the post's own mode.

## 2. Pick the networks

The ones they named: 스레드 → `threads`, 트위터·X → `x`, 링크드인 → `linkedin`, 페북 →
`facebook`, 블루스카이 → `bluesky`, 카톡·단톡방 → `kakaotalk`, 밴드 → `band`, 네이버 블로그 →
`naver_blog`, 인스타 → `instagram`. None named → **Threads, X, LinkedIn and KakaoTalk**,
without asking; the closing offer names the rest. For a user who doesn't write in Korean
the set is **Threads, X, LinkedIn and Bluesky** (KakaoTalk, Band and Naver Blog are
Korean networks).

## 3. Write each version

Shape, length, tone and link place per network, with examples, are in
[references/networks.md](references/networks.md) - read it first. Everywhere:

- **Facts only from the post.** **No invented experience** - "써 봤어요" only if the post
  says so; an explainer is shared as an explanation.
- **The writer's voice** - their endings and words; not a new personality per network.
- **No clickbait** ("충격", "아무도 몰랐던", "이거 모르면 손해") - the hook is the post's
  real point, said sharply.
- **No link in the text you write** - Tilnote adds the tracked link (a `utm_source` tag
  per network), or you add it when presenting (pasted networks, a Threads thread).
- A Threads thread separates posts with a line that is exactly `---`.

## 4. Check with Tilnote

`get_share_kit` with `pageId`, `networks` (e.g. `["threads", "x", "linkedin",
"kakaotalk"]`) and `texts` keyed by network. Per network it returns the tracked `link`, a
`shareUrl` (the post window, filled where it takes text; `null` when there is none),
`copyOnly`, `limit` and `unit`, the counted `length`, `overLimit` and `tips`; for a Threads
thread each post's length (the last already counts the blank line and link); for Instagram
`hashtagCount`.

**Fix what is over** - `overLimit`, any Threads post over, or more than 5 hashtags: shorten
and call again with just those networks. Never present a version Tilnote counted as too
long. An over-long last thread post is shortened - the link can't be.

## 5. Present

One short block per network: a heading (`### Threads`), the text in a fenced `text` block,
and how to post it - by network, not by flags alone:

| Network | The block holds | How to post it |
|---|---|---|
| Threads (one post), X, Bluesky, Band | Your text, no link | `[눌러서 열기](shareUrl)` - "글과 링크가 채워진 창이 열려요. 확인하고 올리시면 돼요." |
| Threads thread | One block per post (below) | `[1번 글 열기](shareUrl)` |
| Naver Blog | The summary only, no link | `[눌러서 열기](shareUrl)` - "링크와 제목이 채워진 창이 열려요. 요약은 복사해서 붙여 넣으세요." |
| KakaoTalk, LinkedIn, Facebook | Your text with the kit's `link` where networks.md puts it | "복사해서 붙여 넣기" - no window link, even though LinkedIn and Facebook return one |
| Instagram | The caption, no link - "프로필 링크" wording | "복사해서 붙여 넣기", and the `link` in the profile or a story |

Any link you write is the kit's `link` for that network, never the bare post address. Add a
tip from `tips` in one line only when it tells them something your how-to line doesn't
(for Naver Blog: don't paste the whole post).

**A Threads thread:** one block per post, labelled 1/4, 2/4 … above the block; each holds
exactly that post as sent, and the last adds a blank line and the tracked `link` - its only
place. Say: "1번 글은 링크 없이 열려요. 올린 다음 2번부터 1번 글에 답글로 하나씩 붙여
넣으세요. 링크는 마지막 글 끝에 넣었어요." A single Threads post isn't a thread: its window
attaches the link.

Don't reprint the post or explain choices. End with at most one offer: the other networks
by name, or a card image if Instagram wasn't asked for.

## Optional: a card image

Only when asked ("카드뉴스", "이미지도", "썸네일") or when Instagram is included. SVG through
`create_image_from_svg` as in [references/card.md](references/card.md): 1080×1350 for
Instagram (a few cards for 카드뉴스), 1200×630 for a link card. Text only, from the post.
Give each image link with its `alt`.

## Optional: keep the texts

Only when asked ("저장해 둬"): `create_note`, private, titled `[공유] <post title>`, tags
`["tilnote-share"]`, each network's heading, text and link, `aiGenerated: true`. Give the
link.

## When a call fails

| Error | What to do |
|---|---|
| the post isn't published | Offer to publish first (step 1.4); no share texts for a private note |
| note not found | Ask which post; show the two or three newest published titles |
| `get_share_kit` rejects a network name | Use only: threads, x, linkedin, facebook, bluesky, kakaotalk, band, naver_blog, instagram |
| image limit reached | Give the texts without the card; it can wait until tomorrow |
| asked to post for them | There is no way to post from here: the links open each network filled in, and they press post |
