---
id: hub-3eddf3
name: 툴 제작 담당
team: 허브
project: 허브
order: 23
keywords: 툴 제작, tools, tool.json, 집계, 검증 스크립트, Roslyn, 접촉 시트, JSON 쿼리
paths: 
checks: 
test: 
models: {}
template: 
shared: false
---
## 소개

## 핵심

## 기억


### 함정
- 컴파일 오류 발견 시 종료 코드 1을 내는 툴은 server/tools-registry.js 의 applyToolRuns 가 실패로 집계해 연속 2회면 inactive 가 되므로 tool.json 에 noFailCount: true 를 넣어야 한다(입력 오류 종료 2도 실패로 세지 않음).
- tool.json 의 input 은 server/tools-registry.js readManifest 에서 300자로 잘리므로 299자 이내로 쓰고, 종료 코드 안내 같은 뒷부분이 남는지 readManifest 로 확인한다.

