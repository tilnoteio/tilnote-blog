# Researching and building the table of contents

A weak table of contents gives ten pages that read like ten blog posts. A good one starts
where the reader is, takes them one step at a time to what they wanted, and slows down
where people get lost. The research finds what belongs, in what order, and where readers
get stuck.

## 1. Tilnote first

- Books made here and an existing book on the subject: as in SKILL.md, "Drafting", step 1.
- `search_notes` with two or three wordings (the Korean term, the English term, a core
  sub-topic: "핸드드립", "pour over", "분쇄도"); `get_note` the two or three that matter. They
  tell you the **level** (notes on basics → a short recap, not a chapter), the **angle**
  (what they keep writing about), **questions** the book must answer ("분쇄도를 바꿔야
  하나?"), and **material** - a note covering a chapter's point is named in its plan ("바탕이
  될 내 노트"); published ones are linked when written, private ones only shape it.

### "이 노트들로 책 만들어줘"

The notes are the main material, so collect them all. Notes they pointed at → exactly
those (from this conversation, a list, a tag - `search_notes` with `tags`, or a period -
`list_notes` pages until the dates pass it). Otherwise `search_notes` with several wordings
and `limit: 50`; unclear which → ask once: "어떤 노트들을 말씀하시는 거예요? 주제나 태그,
기간을 알려 주세요." `get_note` any note whose excerpt doesn't show what it covers.

Group them by theme (each group a chapter candidate), check the groups against the web map
for gaps a reader would miss, and list each chapter's notes in its plan. The 목차 노트 gets
`- 비공개 노트: 장에 써도 돼요`. In the draft, say how many notes you found and which you left
out, and above the closing question: "장은 이 노트들을 바탕으로 새로 써요. 노트는 그대로
두고, 공개한 노트는 각 장에서 링크해요. 다른 사람 이름이나 회사, 돈·건강 이야기는 장에 넣지
않아요." If they want the notes themselves as pages, say this skill writes new chapters, and
they can put notes into a book in Tilnote's book editor on the web.

## 2. The brief

| | Default when unsaid |
|---|---|
| 주제 | always given (for "이 노트들로", from the notes) |
| 누구를 위한 책 | the user, at the level their notes and words suggest |
| 다 읽으면 할 수 있는 것 | the most common goal for this reader and subject |
| 분량 | 8-10장, 장마다 10분 안팎 (3,000-5,000자; in English 1,100-1,800 words) |
| 언어 | the user's |
| 말투 | ~요체, 처음 나오는 말은 풀어서 (or the user's wish) |

Ask only when level or goal is missing and the books would differ a lot, with choices:

> 어떤 책이면 좋을까요? ① 처음 배우는 입문서 ② 실무에 바로 쓰는 책 ③ 원리를 깊게 파는 책 -
> 다 읽고 나서 하고 싶은 일도 한 줄로 알려 주시면 거기에 맞춰 짤게요.

Otherwise write your assumptions at the top of the draft.

## 3. Map the subject on the web

Only if you can search: three passes of one to three searches, relying on four to eight
pages you could read. English too for global subjects; local sources for law, tax, public
programs, local markets.

| Pass | Search for | Gives |
|---|---|---|
| Structure | official learning paths, course syllabi (`syllabus`, `강의계획서`), well-regarded books' contents (publisher or bookstore pages) | the core, and its order |
| Recent changes | `<주제> <this year> changes`, release notes, deprecated, 개정, 새 버전 | what must be current, what to drop |
| Sticking points | 자주 하는 실수, 헷갈리는 개념, FAQ, community questions | where to slow down |

Prefer official, university, publisher and known course pages; skip SEO lists and
machine-written pages. With no syllabus online (a craft, a hobby), use makers',
associations' or schools' guides and say under 뼈대 what the order rests on. Keep each
relied-on page's exact title, address and what you took; only those go in "참고한 자료". A
subject that barely changes gets one recent-changes search and the draft says nothing
important changed. **No search** → build from what you know, say once "웹 검색을 쓸 수 없어서
제가 아는 내용으로 짰어요. 최근 바뀐 점은 확인하지 못했어요.", and leave out "참고한 자료".

## 4. Build it

- **Core:** a topic in at least two structure sources belongs.
- **Choose by the goal** - practical → tasks, deep → how it works, exam → its scope. Name
  what you dropped so they can ask for it back.
- **Sticking points:** a big one gets a chapter, a small one a key point where it bites.
- **Current:** today's way; the old way only as a contrast where readers still meet it.
- **Order:** note each chapter's prerequisites; none needs a later one; two that need each
  other are one chapter.
- **Chapter 1 starts where the reader is** - their problem or a first small win, not
  history or definitions.
- **A running example** for practical subjects, growing through the book, from their own
  situation when their notes show one.
- **Size:** 8-10 chapters (6-12 when the goal needs it), 3-5 key points each. Under 5 is a
  long post; over 12 is two books.
- **Titles:** about 25 characters, saying what the reader gets ("Pod 하나로 시작하기"), no
  numbers.
- **Your own work:** never one source's chapter list, titles or wording.
- **The promise:** "이 책을 다 읽으면 ~할 수 있어요."

Keep per chapter, for the 목차 노트: title, one line, goal, 3-5 key points, chapters it
needs, what to look up, the notes it builds on. Before showing, check: the promise is
reachable; every chapter moves toward it; every idea is taught no later than it is used; no
two chapters make the same point; every question in their notes is answered; chapter 1 is
startable at the stated level.

## 5. The draft

One message: title, one line per chapter, then how it was made. Key points only on "자세히".

```
"쿠버네티스, 도커 다음 단계"
- 이 책을 다 읽으면: 내 앱을 쿠버네티스에 올리고, 고장 났을 때 어디를 봐야 할지 알 수 있어요.
- 누구를 위한 책: 도커로 컨테이너는 띄워 봤지만 쿠버네티스는 처음인 개발자
- 분량: 10장, 장마다 10분 안팎
- 함께 쓰는 예제: 할 일 앱 하나를 클러스터에 올리고 키워 가기

1. 컨테이너만으로는 왜 모자랄까 — 서버가 늘 때 생기는 문제에서 출발
2. 내 컴퓨터에 클러스터 띄우기 — 10분 만에 첫 클러스터
3. Pod 하나로 시작하기 — 쿠버네티스가 다루는 가장 작은 단위
…

어떻게 짰는지
- 뼈대: 공식 문서 학습 경로와 강의 계획서 두 곳에 공통으로 나오는 순서를 따랐어요.
- 최근 바뀐 것: ○○이 기본이 되어서 6장에서 그 방식으로 다뤄요.
- 많이 막히는 곳: 서비스와 네트워크에서 많이 막혀서 7장을 따로 뒀어요.
- 뺀 것: 클러스터 운영·보안 설정은 앱 개발자 목표와 멀어서 뺐어요.

참고한 자료
- [공식 학습 경로 페이지의 제목](<URL>) — 공식 학습 순서
- …

내 노트에서 가져올 것
- "도커 컴포즈 정리" → 2장

장마다 다룰 내용까지 보시려면 "자세히"라고 해 주세요.
이대로 책을 만들까요? 빼거나 더할 장, 순서, 깊이를 말씀해 주세요. 전체 방향이 다르면 그것도 말씀해 주세요.
```

When "내 노트에서 가져올 것" names private notes (not for "이 노트들로"), end it with: "비공개
노트는 책을 맞추는 데만 쓰고 장에는 옮기지 않아요. 넣어도 되면 말씀해 주세요." Leave out
empty sections. On "자세히" ("details"), show each chapter's goal and key points with the
same question. For a user who doesn't write in Korean, the same draft with the labels in
their language.
