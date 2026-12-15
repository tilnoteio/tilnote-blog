# The upgrade, area by area

An upgrade grows a post that already works; it doesn't rewrite it. Returning readers should
recognise it, and search engines should still find what they ranked.

## 최신화 - what goes stale

**Look for** prices and plans, versions, model names, limits, release status (베타, 미리보기,
출시 예정), policies and laws, and words tying a sentence to a moment - "현재", "최신",
"아직", "곧", "이번 달", "올해".

**Check** each against its primary source (pricing page, release notes, official docs, the
law or announcement) and open it; a news article is second best - say which you used.
Never a number from memory or an unopened snippet.

- Still true → leave it. Adding "2026년 11월 기준" to an unchanged fact is fake freshness.
- Changed → correct it in place, in the post's endings, dated and cited: `현재 최신 버전은
  Next.js ○○이다(2026년 11월 기준).[^1]`
- Gone (a product ended, a free tier closed) → say so in that sentence ("2026년 9월에
  서비스가 끝났다"); don't quietly delete the section.

**The writer's results stay** - what they saw then. If the product changed enough, add one
dated sentence after it ("2026년 11월 버전에서는 다를 수 있어요").

**Can't search** → change nothing here; list the facts you couldn't check, and offer one
line near the top: "이 글의 요금과 버전은 2025년 2월 기준이에요."

## Marking what changed

- Next to each corrected fact: "(2026년 11월 기준)" ("(as of November 2026)" in English).
- When a fact changed, one line at the very top, in the post's voice:
  `> 2026년 11월 업데이트: 버전과 설치 명령을 지금 기준으로 고쳤다.` (English: `> Updated
  November 2026: <what changed>.`). A later upgrade replaces that line - never a second.
- Nothing factual changed → no update line. The original publish date stays; don't write
  the post as if new.

## Citing what you add

Existing links stay. A source for a corrected fact:

- The post has `## 참고` / `## References` footnotes → the next free number `get_note`
  prints, its line `append`ed to that section in the same `edit_note`. Don't renumber.
- It has none → `[^1]` after the sentence and a `## 참고` section at the very end
  (`append` with no `section`, `content` starting with the heading), the page's own title
  as link text (`[` `]` escaped). Only pages you opened.

## 더하기 - where a new piece goes

If the post already says it, improve that sentence (a number, date, source) instead.

| What | Where |
|---|---|
| A corrected fact | In place |
| Their result or experience | End of the section it is about - continuing its last paragraph, or (starting with a month) as the next paragraph |
| Their view | Where the post concludes - or the opening, if it is the point |
| An answer to a reader's question | Where the question comes up - not inside their own account ("써 보니"); next to it. A short FAQ only from their questions, before `## 참고` |
| A new subtopic from a source | Its own section next to the related one, before `## 참고` - only when more than a sentence or two |
| A follow-up post's link | Near the top: "이후 바뀐 내용은 [○○](<publicUrl>)에 정리했다." |

**A source they bring:** already in the post → say so, it confirms it; new → in, cited;
contradicts → the newer primary source wins (keep what was once true only when the change
is worth knowing: "처음엔 무료였는데 2026년 9월부터 유료다"); the source itself outdated →
use the newest primary source and say so; a news article citing a primary source → cite
the primary source; nothing you can open backs it (a talk, a book) → in on their word,
origin in the sentence ("○○ 밋업 발표에 따르면 …"), no footnote; someone else's text →
retold in the writer's voice, at most a short quote with its origin.

**Leave the rest as it was** - untouched sections word for word, with their punctuation and
line breaks; change their sentence only where the addition needs it. **Their words** go in
as said, first person, spelling fixed only - no added hedges ("체감상", "대략").

## 정리 - keeping a grown post readable

Fold a repeated point into the earlier one; join a one-sentence section to its neighbour;
move what landed at the end to its place; keep headings saying the answer (rename only when
what's under it changed); keep the opening answering the title, mentioning new coverage.
Two topics → a follow-up post, linked. Shorter is fine. Tidying moves and folds - it doesn't
reword their sentences - and the report names what moved and what was dropped.

## 검색 - title, opening, summary, cover

- **Title on a post with views:** keep its search term and first words; change only a
  label ("○○ 생각") or what is now wrong ("2025년 최신 비교" → "2026년 비교"). A post with
  few views can take a better title more freely ([seo.md](../../../shared/seo.md)).
- **Opening:** answers the title in two or three sentences - bring their sentence forward
  rather than writing a new one, unless no answer exists in the post.
- **Headings** say the answer or the step, not "결과", "마무리".
- **Summary** missing → one lead sentence and up to three "- " lines from the post.
- **Cover** missing (`Cover: none`, and no photo of their own) → draw one
  ([cover.md](../../../shared/cover.md)). Never replace a cover unasked.
- **Tags:** up to five search words; filing labels (`AI`, `메모`, `TIL`) give way.

## 연결 - links to their own posts

- To related **published** posts: a later follow-up first, near the top; then one or two
  that go deeper on a step this one skims. One to three links.
- Only the `publicUrl` the tools return; skip a null one; never the `url` (the private
  editor).
- Only this post is edited; offer an older post's link back as its own upgrade.
- An outside link whose page is gone → its new address or an equivalent official page you
  opened, named before it goes in.

## 작성자 몫 - what only they can add

One question in the first message, tied to a place in the post ("'이런 분께' 절 - 지금은
어느 요금제 쓰세요?"); others only as the conversation brings them. Always optional - the
upgrade goes in without answers. An answer goes in close to their words, first person;
never written for them, not even as a placeholder.

## What an upgrade doesn't do

Merge two posts or move one to a new address; turn one kind of post into another; pad. An
empty paragraph cut is an upgrade too.
