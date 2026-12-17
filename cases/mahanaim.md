# Mahanaim · 실행 가능한 문서 예제를 갖춘 Nim 프레임워크

라우팅과 요청 처리, 플러그인과 의존성 등록, HTTP와 저장소 어댑터의 경계를 명시하는 Nim 프레임워크입니다. 현재 공개 저장소는 개발 프리뷰입니다.

Windows에서 Nim 2.2.4와 MinGW GCC로 로컬 작업 트리의 `nimble docsExamples`를 실행했습니다. 예제 10개가 통과했습니다.

| 보고 싶은 내용 | 예제 | 확인한 출력 |
| --- | --- | --- |
| 라우팅과 애플리케이션 생명주기 | [최소 앱](https://github.com/hakunamta00700/mahanaim/blob/main/examples/minimal_app.nim) | `minimal-app-ok` |
| 서비스 등록과 플러그인 로딩 | [플러그인](https://github.com/hakunamta00700/mahanaim/blob/main/examples/plugin_extension.nim) | `plugin-extension-ok` |
| OpenAPI와 TypeScript 클라이언트 산출물 | [API 산출물](https://github.com/hakunamta00700/mahanaim/blob/main/examples/api_artifacts.nim) | `api-artifacts-ok` |
