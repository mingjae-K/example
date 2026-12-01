# 프로젝트 안내 (Claude용)

- 항상 한국어로 답할 것. 사용자가 영어로 질문해도 한국어로 답한다.
- 이 프로젝트는 브라우저에서 동작하는 간단한 할 일 목록 앱이다.
- 파일 구성: index.html 하나에 HTML, CSS, JavaScript가 모두 들어 있다.
- 사용자는 Claude Code를 처음 쓰는 초보자이므로, 변경 내용을 쉬운 말로 설명한다.

## 모델 역할 분담

- 기본 작업은 메인 모델(Sonnet)이 한다. (`.claude/settings.json`의 `model`)
- 복잡한 계획을 세울 때, 같은 오류가 반복될 때, 작업을 끝냈다고 말하기 전 결과 검토가 필요할 때는 어드바이저(Opus)에게 조언을 구한다. (`.claude/settings.json`의 `advisorModel`)
- 파일 찾기, 단어 검색, 웹페이지 읽기 같은 단순 조회 작업은 기본 제공 Explore/web-fetch 대신 `haiku-helper` 서브에이전트(Haiku)에게 맡긴다.
