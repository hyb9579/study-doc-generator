# 학습 문서 작성

학습 목표와 독자의 배경지식을 기준으로 개념의 관계를 정리하고, 목차를 검토한 뒤 Markdown 또는 HTML 학습 문서를 만듭니다. 단순한 개념 질문에는 적용하지 않습니다.

## 사용 예시

> study-doc-generator로 초보자를 위한 이진 탐색 학습 문서를 Markdown으로 작성해 줘. 정렬이 필요한 이유와 탐색 범위 변화를 Mermaid로 보여 주고 자기점검 문제를 넣어 줘.

> 기존 문서 모음에 편입할 HTML 학습 문서를 작성해 줘. 라이브러리 위치는 작업 폴더의 docs/이고, 작성 전 목차부터 보여 줘.

## 출력과 편입 조건

- 기본적으로 독립 문서 또는 서로 연결된 문서 묶음을 전달합니다.
- 편입 의사와 라이브러리 위치가 모두 확인되면 기존 문서와 연결합니다.
- 목차를 먼저 요청하거나 학습 경로가 크게 달라지는 선택지가 있으면 작성 전에 확인합니다.
- Mermaid 표시와 HTML 상호작용은 문서를 여는 환경에 따라 달라집니다. 해당 환경에서 동작하는 표현을 선택합니다.

## 지침과 참고 자료

- [실행 지침](SKILL.md)
- [시각화 선택 기준](references/visualization-selection.md)
- [시각화 기법](references/visualization-methods.md)
- [적용 예시](references/visualization-examples.md)

## 설치

이 저장소의 `SKILL.md`와 `references/`를 같은 폴더에 두고 폴더 이름을 스킬 이름과 일치시킵니다. 별도 패키지를 설치할 필요는 없습니다.

설치 위치와 호출 방법은 [Codex](https://developers.openai.com/codex/skills/) 또는 [Claude Code](https://code.claude.com/docs/en/skills) 공식 안내를 참고하세요.
