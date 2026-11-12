# [Claude Code 작업 지시서] HEX Protocol Analyzer (v2)

- 기획자: 차준근
- 출처: 패들릿 build02 「09 · 차준근」 — 11-04 「Hex Protocol Analyzer SRS v2.0」(워드), 11-12 「통신 프로토콜 16진수 해석기 추가 수정 기획안」(워드, HEX RAW DATA 자동 해석 웹 프로그램 개발 기획서)
- 저장소: build-2611-09 · 배포 https://build-2611-09.jobability.co.kr/ · v1.0 은 `v1/`

---

## 0. Claude Code에게 — 작업 방식

1. 우선순위는 **해석 정확성 → 등록 편의성 → 데이터 관리 → 화면** 이다(기획서 11절).
2. **새 HCESPN 마다 해석 코드를 쓰지 않는다.** Byte Mapping · Type · Endian · Resolution · Offset · 수식 · 특수조건을 정의로 등록해 푼다. 새 유형이 필요하면 `TYPES` 와 `decodeDef` 에 유형을 더한다.
3. **문서가 어긋나거나 불명확하면 추정해서 적용하지 않는다.** S.P 범위와 Length 불일치, 특수조건 적용 범위, 프로토콜 버전은 「확인 필요」로 알린다. 해석할 수 없는 값에 환산값을 만들지 않는다.
4. 규칙은 `js/hcespn.js` 에만 두고 `test/logic.test.js` 로 고정한다. 기획서의 인수 기준(3C 00 00 00 → 60, 1A 0B 04 0D 1E 2D → 2026-11-04 13:30:45, A1 = 31 bytes · B1 = 71 bytes)은 지우지 않는다.
5. 저장 구조(protocols · hcespns · analyses)의 칸 이름을 바꾸지 않는다 — 서버 DB 로 옮길 때의 표다. 칸을 더할 때는 `blankProtocol` · `blankDef` 에 기본값과 함께.
6. 실제 사내 프로토콜 문서 · 수신 로그를 저장소에 넣지 않는다. 들어 있는 예시는 기획자가 기획서에 실어 공개한 A1 · B1, HCESPN 16 · 90 · 127 · 128 뿐이다.
7. 외부 CDN · 서버 · AI 호출을 넣지 않는다.

## 1. 한 줄 요약

통신 프로토콜 표와 HCESPN 정의를 등록해 두면 16진수 RAW DATA 의 Message Type 을 찾아 Byte 별 의미와 환산값을 자동으로 해석하는 브라우저 도구입니다. Byte 에 마우스를 올리면 해석이 보이고, 새 HCESPN 은 코드 수정 없이 등록만으로 늘어납니다.

## 2. 요구사항 → 구현

| 기획서 요구 | 구현 |
|---|---|
| 메뉴 4개 — 대시보드 · 프로토콜 관리 · HCESPN 관리 · RAW DATA 해석 | 왼쪽 사이드바 4개 메뉴. 대시보드에 프로토콜 · HCESPN 현황, 미등록 HCESPN, 최근 분석 이력, 최근 수정 프로토콜 |
| 통신 주체(발신자 · 수신자) | 발신자 MCU · RMCU · 인증장치 + 직접 추가, 수신자 기본 Server |
| 프로토콜 표 복사 · 붙여넣기 등록 | 탭 구분(엑셀) · 마크다운 · 「S.P: …」 글 꼴을 읽어 S.P · Length · Parameter Name · HCESPN · 비고 추출 → 미리보기 표에서 수정 → 저장. 비고 열 없어도 됨 |
| 자동 검증 | 필수 열 누락 · S.P 겹침 · 빈 구간 · S.P 범위와 Length 불일치(고치지 않고 알림) · Message Type 자동 추출 · HCESPN 등록 여부 · 중복 등록 |
| Message Type 별 프로토콜 · 버전 · 누적 저장 | 발신자 + Message Type + 버전 단위로 저장. 「새 버전으로 저장」 시 이전 버전 보관, 이전 버전으로 재해석 |
| HCESPN 등록 — 원문 붙여넣기 → 자동 구조화 → 확인 → 저장 | 번호 · 이름 · Data Length · Byte 별 항목 · Resolution · Offset · 유효범위 · Endianness · 특수조건을 찾아 칸에 넣고, 확인 뒤 저장 |
| 환산식 유형 7가지 | 수치(그대로 · 선형) · 날짜/시간 · 열거 · 반복 배열(하위 필드) · 특수조건(Not available) · 사용자 정의 수식(RAW · RES · OFFSET, 사칙연산만 — 코드 실행 없음) + HEX 그대로 |
| RAW DATA 입력 — 직접 · Excel | 여러 줄 붙여넣기, Excel 3열(수신일자 · 수신 시간 · 메시지). 공백 · 줄바꿈 · 0x 제거, 대문자화, 잘못된 글자 위치 · 홀수 자릿수 알림 |
| 프로토콜 자동 선택 | 첫 Byte = Message Type 으로 검색. 여러 발신자에 있으면 발신자 선택 요청, 버전이 여럿이면 가장 높은 버전으로 풀고 선택 요청 |
| RAW DATA Viewer — Byte 별 Hover 해석 · 색상 구분 | Byte 마다 칸, Parameter 마다 색, 올리면 Byte 위치 · RAW · Parameter · HCESPN · 환산식 · 해석 결과 · 검증. 같은 값의 Byte 를 함께 강조 |
| 상세 해석 결과표 · Excel 다운로드 | Start Position · Length · Parameter Name · HCESPN · RAW HEX · Decimal · Physical · Unit · Status. 엑셀 2시트(메시지요약 · 해석결과)에 수신일자 · 발신자 · Type · 프로토콜 버전 · 오류 포함 |
| 오류 처리 8가지 | 미등록 Type · HCESPN 미등록(RAW 유지) · 길이 불일치(부분 해석 / 초과 Byte 보존) · 잘못된 HEX · 환산식 오류(원본 보존) · 특수조건 · 버전 불명확 · Excel 일부 행 오류 — 해석할 수 없으면 값을 만들지 않음 |
| 데이터베이스 영구 저장 · 이력 | 브라우저 저장(localStorage) + 백업 JSON. 분석 이력 500건(적용 프로토콜 · 버전 기록, 다시 해석). 서버 DB 는 이번 범위 밖 — 구조는 표 모양으로 맞춤 |
| 불명확하면 추정하지 않고 확인 요청 | S.P · Length 불일치, 특수조건 적용 범위, 버전은 자동으로 정하지 않고 「확인 필요」로 표시 |

## 3. 해석 규칙 (테스트로 고정)

- Start Position 은 1 부터 셉니다. Message Type 은 첫 Byte 입니다.
- HEX 는 공백 · 줄바꿈 · 쉼표 · 0x 를 걷고 대문자로 만듭니다. 16진수가 아닌 글자나 홀수 자릿수가 있으면 해석하지 않고 위치를 알립니다.
- 프로토콜은 Message Type(+ 발신자)으로 찾습니다. 버전이 여럿이면 가장 높은 버전으로 풀고 고르라고 알립니다. 보관된 버전은 자동 선택에서 뺍니다.
- 다중 Byte 수치는 Endianness 대로 읽습니다(Little = 앞 Byte 가 하위). 3C 00 00 00 → 60.
- 선형 환산 Physical = RAW × Resolution + Offset. 유효범위 밖이면 값은 보여 주되 「확인」으로 표시합니다.
- 날짜 · 시간(6 bytes): Year = 2000 + RAW, Month 1~12 · Day 1~31 · Hour 0~23 · Minute · Second 0~59. 범위 밖이거나 없는 날짜면 날짜로 환산하지 않습니다. 1A 0B 04 0D 1E 2D → 2026-11-04 13:30:45.
- 반복 배열은 하위 필드의 Byte 구간마다 따로 환산합니다. 필드에 비운 Resolution · Offset · Unit 은 HCESPN 의 값을 씁니다.
- 특수조건은 적용 범위(하위 필드마다 / 전체)를 정한 것만 적용합니다. 「확인 필요」는 적용하지 않고 알립니다.
- 사용자 정의 수식은 RAW · RES · OFFSET 과 사칙연산 · 괄호만 씁니다. 오류면 값을 만들지 않습니다.
- 프로토콜보다 짧으면 읽을 수 있는 항목까지만 풀고, 길면 초과 Byte 를 미정의로 둡니다. HCESPN 미등록 · 길이 불일치 항목은 RAW HEX 만 보여 줍니다.
- S.P 범위와 Length 가 어긋난 표는 고치지 않고 알립니다.

## 4. 이번 판에서 하지 않는 것

- 서버 DB(PostgreSQL) · FastAPI · 로그인은 넣지 않았습니다. 등록정보는 한 브라우저에만 있고 백업 JSON 으로 옮깁니다 — 여러 사람이 함께 쓰려면 서버가 필요합니다.
- HCESPN 원문 자동 구조화는 「Byte n-m: 이름」「Resolution: 1 sec/bit」 같은 글 꼴을 읽습니다. 표로 된 원문이나 다른 표현은 직접 입력해야 할 수 있습니다.
- 비트 단위 필드와 부호 있는 정수는 이번 판에 없습니다(v1.0 에는 있음). 필요하면 다음 판에 넣습니다.
- CRC · Checksum · 종료 Byte 검증은 없습니다(사양 미확정).
- 프로토콜 · HCESPN 변경 이력의 차이 비교 화면은 없습니다(버전 보관과 재해석만).

## 5. 기획자가 「개발 전 확인」으로 남긴 것(답을 받으면 반영)

- RAW DATA 의 첫 Byte 가 항상 RMS Message Type 인가
- Start Position 이 1 부터인가
- 다중 Byte 데이터가 모두 Little Endian 인가
- HCESPN 128 의 「byte4 = 0xFF → Not available」 적용 범위
- HCESPN 127 의 Byte 범위(원문 S.P 8-51 과 Length 24 bytes 불일치)
- RAW DATA 와 프로토콜 버전의 매칭 기준, 사용자 범위 · 접근권한
