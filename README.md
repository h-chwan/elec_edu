# 전기기사 오답노트

개인 학습용 전기기사 기출문제 관리 웹앱입니다.

## GitHub Pages 배포
1. 저장소 루트에 `index.html`을 업로드합니다.
2. Settings → Pages → Deploy from a branch를 선택합니다.
3. Branch는 `main`, 폴더는 `/ (root)`로 설정하고 Save를 누릅니다.

## 기능
- 객관식/주관식 문제 등록 및 풀이
- 사진 첨부
- LaTeX 수식 입력 및 MathJax 표시
- 과목/연도/회차 분류, 랜덤 모의고사, 오답 재풀이
- 학습 통계
- 앱 자체 JSON 백업/복원
- 제미나이 문제 JSON 가져오기

## 제미나이 JSON 가져오기
문제 관리 앱의 `백업·복원` 메뉴에서 `.json` 파일을 선택하면 됩니다.
지원하는 입력 구조는 최상위가 문제 배열인 형태이며, 다음 필드를 읽습니다.

- `id`, `number`
- `subjectId`, `subjectName`
- `question`, `options`
- `answer`, `answerLabel`
- `explanation`, `examHistory`, `hasDiagram`

`answerLabel`의 ①~⑥ 표시를 우선 사용해 정답 선택지를 판별합니다. `answerLabel`이 없으면 `answer`를 0부터 시작하는 선택지 인덱스로 해석합니다. 가져올 때 기존 문제에 추가하거나 기존 데이터를 교체할 수 있습니다.

## 데이터와 개인정보
문제 데이터는 서버로 전송되지 않고 각 브라우저의 `localStorage`에 저장됩니다. PC와 휴대폰은 기본적으로 별도 저장소이므로, 앱의 백업/복원 기능으로 옮기세요.
GitHub Pages는 웹앱 소스가 공개됩니다. 개인 문제 데이터나 민감한 정보를 저장소에 커밋하지 마세요.

수식 렌더링은 MathJax CDN을 사용하므로 인터넷 연결이 필요합니다.
