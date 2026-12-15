# Korean that reads as AI-written

Readers spot these within a paragraph, and once they do they stop trusting the rest -
including the parts the writer wrote.

How far to apply it depends on the skill:

- **Drafting a post** (write-post): avoid these. The writer's own sentences are never
  "fixed" toward or away from anything here except spelling.
- **Polishing a post** (upgrade-post): at the level the user asked for (its "How far to
  go"). For "맞춤법 봐줘", spelling and spacing only; for "다듬어줘", "AI 티 안 나게" and
  above, rewrite these phrases, keeping the writer's meaning, facts and voice and adding
  nothing they didn't say.
- **A book chapter** (make-book): the same fixes in the book's voice - the 목차 노트's
  말투, no first person, no experience nobody gave you; an empty sentence is cut, not
  asked about.

`내 문체 메모` (or the 목차 노트's 말투) wins over this list: a phrase it lists as the writer's own
is never changed. A phrase merely appearing in pasted text is not evidence that the
writer chose it - an AI draft they pasted has these too.

## Openings and closings

- "~에 대해 알아보겠습니다", "~를 살펴보겠습니다", "오늘은 ~를 소개해 드리려고 합니다"
  → open with the question or the problem itself.
- "결론적으로", "요약하자면", "이상으로 ~를 마치겠습니다"
  → end on the writer's view or the next step, not a recap.
- A summary sentence at the end of every paragraph.

## Translationese

- "~를 통해", "~에 있어서", "~함에 있어", "~로 인해" stacked in one sentence.
- "~하는 것이 중요합니다", "~할 필요가 있습니다" as filler conclusions.
- Passive where Korean would be active: "~가 진행되었습니다" → "~를 했다".
- English word order kept: long noun phrases before the verb, "그것은".

## Empty words

- "다양한", "효율적인", "혁신적인", "획기적인", "강력한", "핵심적인 역할"
- "여정", "세계", "열쇠", "게임 체인저"
- Hedges with nothing behind them: "~라고 할 수 있습니다", "~인 것 같습니다" (when it isn't
  the writer's actual uncertainty).

## Shape

- Everything in bullets; prose turned into lists of noun phrases.
- An emoji on every heading; bold on every other phrase.
- Mechanical "첫째, 둘째, 셋째" and three-item lists everywhere.
- Every sentence the same length and rhythm.

## Before and after

Each "after" keeps the facts that were already there and adds none. When a sentence
is empty - "다양한 장점" with nothing behind it - the fix is to cut it or to ask the
writer what they meant, not to fill it with content of your own. Match the writer's
sentence endings: the examples use whichever ending the surrounding text used.

1. **Opening**
   - 전: 이번 글에서는 Next.js 환경 변수 문제에 대해 알아보겠습니다.
   - 후: 도커로 배포한 Next.js 앱에서 NEXT_PUBLIC_API_URL 이 undefined 로 나왔다.

2. **Closing recap**
   - 전: 결론적으로, 로컬 LLM은 개인정보 보호와 비용 측면에서 다양한 장점을 제공한다고 할 수 있습니다.
   - 후: 회의록 요약 정도면 지금 노트북으로도 충분했어요. 긴 글쓰기는 아직 답답하고요.
   - (The "after" is the writer's own view from earlier in the post, moved to the end.
     If they gave none, end on the last real point and cut the recap.)

3. **Stacked translationese**
   - 전: API 호출을 통해 데이터를 가져오는 것에 있어서 에러 처리를 하는 것이 중요합니다.
   - 후: API로 데이터를 가져올 때는 에러 처리부터 챙겨야 한다.

4. **Passive**
   - 전: 설정 파일의 수정이 진행되었고, 이후 재배포가 이루어졌습니다.
   - 후: 설정 파일을 고치고 다시 배포했다.

5. **Empty praise**
   - 전: 혁신적인 기능으로 업무 효율을 획기적으로 높여 주는 강력한 도구입니다.
   - 후 (the writer said "회의록 정리가 30분에서 5분으로 줄었다"): 회의록 정리가 30분에서 5분으로 줄었다.
   - 후 (the writer gave no number): cut the sentence, or ask "얼마나 빨라졌는지 숫자가 있으면 넣을게요".

6. **Hedge with nothing behind it**
   - 전: 이 방법이 더 나은 선택이라고 할 수 있을 것 같습니다.
   - 후: 이 방법이 낫다.
   - 후 (the writer really isn't sure): 한 번만 해 봐서, 늘 이게 낫다고는 아직 못 하겠다.

7. **Bullets standing in for sentences**
   - 전:
     - 빠른 설치
     - 간편한 사용
     - 다양한 모델 지원
   - 후: 설치는 명령어 한 줄이면 끝났다. 모델은 이름만 바꿔서 받으면 된다.

8. **Emoji headings and bold everywhere**
   - 전: `## 🚀 시작하기` / **정말 중요한** 포인트는 바로 **설정**입니다!
   - 후: `## 설치하기` / 중요한 건 설정이다.

## What to do instead

Write as the writer talks or writes: their sentence endings (존댓말 or 반말, "~했다" or
"~했어요"), their plain words, their level of detail, their jokes if they made any. A
sentence the writer actually said, lightly cleaned, beats a polished sentence they
never would have said. A chapter is in the book's voice instead: plain sentences and
examples from the running example.
