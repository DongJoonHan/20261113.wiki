# v0.1.0 릴리즈 노트

- 릴리즈 일자: 2026-11-13
- 커밋: `5587269`
- 이전 버전: 없음 (첫 릴리즈)

## 해결된 이슈

- #1 테스트 결과를 분석
- #2 결과를 웹 페이지로 보여주는 기능
- #3 차수별 결과 수집 및 폴더 저장
- #4 차수 간 트렌드 집계
- #10 REST API 제공
- #13 테스터 서브에이전트 및 시스템 테스트 케이스 생성 스킬 추가
- #16 릴리즈 자동화: 버전별 Wiki 릴리즈 노트 + 체크섬, 릴리즈 전 시스템 테스트
- #22 API 파라미터 검증 오류(422) 응답이 {"detail": 문자열} 형식이 아님

## 변경 커밋

- test(#21): v0.1.0 시스템 테스트 케이스 및 실행 결과 (`17be4d6`)
- fix(#22): 파라미터 검증 오류 422를 {"detail": 문자열} 형식으로 응답 (`1578eae`)
- test(#22): 파라미터 검증 오류 422의 응답 형식 검증 추가 (`604f0b0`)
- feat(#2): 결과 웹 페이지 구현 (`941eee5`)
- test(#2): 웹 페이지 테스트 작성 (`1b4771b`)
- feat(#10): REST API(/api/v1) 구현 (`ef8b837`)
- test(#10): 서비스 계층과 REST API 테스트 작성 (`269d7e4`)
- feat(#4): 차수 간 트렌드 집계 구현 (`60617aa`)
- test(#4): 차수 간 트렌드 집계 테스트 작성 (`229d806`)
- chore(#16): 릴리즈 자동화와 릴리즈 전 시스템 테스트 절차 추가 (`3e1609f`)
- feat(#3): 차수별 결과 저장소 구현 (`f3a02ff`)
- test(#3): 차수별 결과 저장소 테스트 작성 (`1b181c1`)
- chore(#13): 테스터 서브에이전트와 시스템 테스트 케이스 스킬 추가 (`d15e94d`)
- feat(#1): JUnit XML 파서와 결과 요약 구현 (`d7172a7`)
- test(#1): JUnit XML 파서와 결과 요약 테스트 작성 (`6bc88b9`)
- build(#1): 패키지 구조와 의존성 설정 (`854f3f3`)
- docs: 개발 계획 및 REST API 설계 추가 (Refs #10) (`53a3327`)
- Add Claude Code setup, Ruff/Pytest CI workflow and project config (`5adcf40`)
- Cluade 기본 설정 등록 (`6f221d0`)
- Update README.md (`e2955b8`)
- Initial commit (`f541dca`)

## 테스트 결과

```
Required test coverage of 100% reached. Total coverage: 100.00%
106 passed, 1 warning in 1.61s
```

## 시스템 테스트

- 대상 버전: v0.1.0 (커밋 c64520f)
- 테스트 베이시스: 37개 중 37개 연결 (100%)
- 테스트 케이스: 기능 38개, 비기능 8개 (제안 8개)
- 실행 결과: Pass 46 / Fail 0 / Blocked 0
- 실패 케이스: 없음
- 확인 필요 항목 (베이시스 모호, 미답변):
  - Q1 (ISSUE-3.C-3, ISSUE-3.AC-2): '시간순'이 오래된 순인지 최신 순인지 (구현: 저장소 목록은 오래된 순, API·웹 목록은 최신 순)
  - Q2 (ISSUE-10.GET-runs): limit=0 처리와 limit 상한 (구현: 최소 1, 최대 1000)
  - Q3 (ISSUE-4.C-1): 성공률 분모(전체/스킵 제외)와 0건일 때 값 (구현: passed/(total-skipped) %, 0건이면 0.0)
  - Q4 (ISSUE-3.C-2): '실행 시각'이 pytest 실행 시각(XML timestamp)인지 등록 시각인지 (구현: 등록 시각)
  - Q5 (ISSUE-4.C-1): '총 소요시간'이 testsuite time인지 testcase time 합인지 (구현: 합)
  - Q6 (ISSUE-10.GET-trend): limit 적용 시 남는 차수가 최근 N개인지 처음 N개인지
  - Q7 (ISSUE-10.ERR-413): 한도 기준이 파일 크기인지 요청 크기인지, 한도와 같은 크기 허용 여부 (현재 해석: 파일 기준, 같으면 허용)

## 산출물 체크섬 (SHA-256)

| 파일 | SHA-256 |
|---|---|
| `pytest_report_viewer-0.1.0-py3-none-any.whl` | `3014a0c6f02d85776c65a28c1a09fffcdc6aacd690f46ab7056b0868a7e08612` |
| `pytest_report_viewer-0.1.0.tar.gz` | `69dbba256a5abc74eda92557969fa05fbdf497796035f0a534108eb40a985021` |

검증: `sha256sum -c SHA256SUMS.txt`
