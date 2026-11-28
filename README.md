# 🧾 (주)제이비지종합건설 전자세금계산서 ERP — 1단계 (완료)

PC 사용 기준의 **전자세금계산서 발행 · 발행내역 · 거래처 관리** 웹앱입니다.
화면(GitHub Pages) + 서버(Google Apps Script) + DB(Google 스프레드시트)로 나뉘며,
기존 `작업사진 등록 웹앱`(`projects/work-photo-web/`)과 **시트·드라이브·스크립트를 공유하지 않는 독립 프로젝트**입니다.

## 접속 주소

| 구분 | 값 |
| --- | --- |
| **화면 (사용자 접속)** | **https://ipcmaker-art.github.io/tax-invoice-erp/** |
| API (Apps Script 웹앱) | https://script.google.com/macros/s/AKfycbz4y4gJcSw0oFRGoL8XFrMdUzzV6ju0nT8OiIqcpmsGZbgiEwza5PgSIptr5S-WJfmQzQ/exec |
| Apps Script 프로젝트 | https://script.google.com/home/projects/16mDBJeXc4jZqARBS_F7jHkteiU_wiDR3aA4EBCsvSTxwRrnLBGpLSRI_/edit |
| DB 시트 | https://docs.google.com/spreadsheets/d/1A7gfSrkMFTOltZavKQcwWn-cb2bXLiOzMjt1yGqcNz4/edit |
| GitHub 저장소 | https://github.com/ipcmaker-art/tax-invoice-erp (공개, main → Pages) |

배포 정보: 웹앱 배포 ID `AKfycbz4y4gJcSw0oFRGoL8XFrMdUzzV6ju0nT8OiIqcpmsGZbgiEwza5PgSIptr5S-WJfmQzQ`(버전 3), 실행 계정 `ipcmaker@gmail.com`, 액세스 `모든 사용자`.

## 초기 계정

| 이름 | 비밀번호 | 권한 |
| --- | --- | --- |
| 손춘목 | `3653a*!` | 최고관리자 |
| 천재 | `1004a*!` | 최고관리자 |

- 비밀번호 5회 오류 → 10분 잠금. 세션은 로그아웃 전까지 유지.
- 첫 로그인 뒤 [👥 직원 관리]에서 비밀번호를 바꾸는 것을 권장합니다.

## 화면 구성

- **첫 화면**: 이름 + 비밀번호 로그인(세션 유지, 5회 실패 10분 잠금)
- **상단 헤더**: `(주)제이비지종합건설 전자세금계산서 ERP` · 예치금 잔액(미연동 시 `미연동 (테스트 모드)`) · 💳 충전하기 · 🔐 공인인증서 등록(상태 표시) · 🏢 우리회사 정보 · ⚙️ 팝빌 연동 설정 · 👥 직원 관리 · 로그아웃
- **탭 1 세금계산서 발행**: 거래처 검색 드롭다운 → 공급받는자 자동 채움, 공급자(우리회사) 빨강 카드 / 공급받는자 파랑 카드, 작성일자·영수/청구·비고, **품목 4줄 기본**(+ 품목 추가), 공급가액·세액(10%)·합계 자동 계산, 발행자 자동 기록
- **탭 2 발행 내역 조회**: 기간·거래처/발행자·상태 필터, 발행자 열, 🖨️ 계산서 인쇄(표준 양식) / 🖨️ 목록 인쇄, 🚫 발행취소(국세청 전송 건은 수정세금계산서 안내)
- **탭 3 거래처 관리**: 상호·사업자번호 검색, 신규 등록·수정·삭제, CSV 일괄등록(+양식 내려받기), 행별 `바로발행`

## 권한

| 권한 | 가능한 일 |
| --- | --- |
| 최고관리자 | 전부 + 직원 관리 + 팝빌 연동 설정 + 전체 로그아웃 |
| 경리 | 발행·취소·거래처 관리(등록/수정/삭제/CSV)·우리회사 정보 |
| 직원 | 발행, 발행내역 조회, 거래처 조회(수정 불가) |

## 데이터 (DB 시트 `제이비지_세금계산서_ERP_DB`)

| 탭 | 내용 |
| --- | --- |
| `거래처` | **58건** (첨부 `고객관리_2026-11-28-….xlsx` 58행 전체 이관) — ID·거래처명·그룹명·사업자번호·대표자·담당자1/2·가격등급·할인율·결제방법·부가세·외상잔액·전화·휴대전화·팩스·이메일·담당직원·최근거래일·우편번호·주소·메모·업태·종목·등록일·등록일시 |
| `발행내역` | 33열 — 계산서번호·작성일자·영수청구·공급자 8항목·공급받는자 8항목·품목JSON·품목요약·공급가액·세액·합계·비고·상태·팝빌관리번호·**발행자**·발행일시·취소일시·취소자·메시지 |
| `회사정보` | 항목/값 (공급자 10항목) |
| `직원` | ID·이름·**비밀번호해시(SHA-256)**·권한·상태·등록일시·최근로그인·메모 — 평문 비밀번호 저장 없음 |
| `설정` | LinkID·SecretKey·모드·팝빌 사업자번호·인증서 상태·예치금 캐시 |
| `로그` | 일시·사용자·동작·대상·내용 (발행·취소·직원·거래처 변경 감사) |

원본 엑셀 특성: 사업자번호가 같은 지점(예: 장보고 유통·농산·축산 등 7건이 `514-81-56749`)이 있어 **58건 중 사업자번호 종류는 51개**입니다. 등록은 58건 전부 했습니다(중복 허용, `client.save`에서만 중복 경고).

## 팝빌 연동

- 지금은 **미연동(테스트 모드)** — 발행 시 `테스트발행`으로 시트에만 기록되고 국세청 전송은 없습니다.
- [⚙️ 팝빌 연동 설정]에 LinkID·SecretKey·모드(테스트/운영)·사업자번호를 저장하면
  `RegistIssue`(발행) / `CancelIssue`(취소) / `GetBalance`(예치금) / `GetChargeURL`(충전) / `GetCertURL`(인증서)를 팝빌 REST API로 호출합니다.
- SecretKey는 저장 후 화면에 나오지 않습니다(앞3·끝4자만). 연동 해제는 LinkID를 비우고 저장.

## 백엔드 API (POST JSON, `Content-Type: text/plain`)

`ping` `init` `login` `me` `logout` `invalidateAll` `staff.list|save|delete` `company.get|save`
`settings.get|save` `popbill.balance|chargeUrl|certUrl|certStatus`
`client.list|save|delete|import` `invoice.issue|list|get|cancel` `stats`

## 검증 결과

- 백엔드 통합 테스트 `python3 test/api_test.py` → **67항목 전부 PASS** (로그인/잠금·권한 3단계·거래처 58건·회사정보·팝빌 설정/마스킹·발행 계산·발행자 기록·취소·세션)
- 브라우저 실사용 검증(스크린샷 `screenshots/`): 로그인 → 거래처 58건 확인 → 바로발행 → 4줄 품목 자동계산 → 테스트발행(발행자 손춘목) → 발행내역 조회 → 계산서 인쇄 PDF → 목록 인쇄 PDF → 발행취소 → 우리회사 정보/팝빌 설정/직원 관리 모달
- 인쇄 결과물: `downloads/세금계산서 · (주)마켓장보고.pdf`, `downloads/발행 내역 목록.pdf`

## 폴더

```
src/Code.template.gs   백엔드 원본 템플릿 (초기 거래처 시드는 seed_clients.json)
src/index.html         화면 원본 (__API_URL__ 자리에 API 주소)
build.py               Code.gs + dist/index.html 생성
finish_deploy.py       배포 후: URL 저장 → 화면 빌드 → DB init → 확인
Code.gs / dist/index.html   산출물
test/api_test.py       라이브 API 통합 테스트
screenshots/           검증 스크린샷 13장
```

## 빌드·재배포

```bash
python3 build.py --url "<exec 주소>"     # Code.gs, dist/index.html 생성
python3 finish_deploy.py "<exec 주소>"   # DB 초기화까지
python3 test/api_test.py                 # 67항목 점검
```

### Apps Script에 코드 넣는 절차 (이번에 쓴 방법)

1. `Code.gs`를 `.txt`로 드라이브에 올리고 미리보기에서 `Ctrl+A` → `Ctrl+C`
2. Apps Script 편집기에서 `Ctrl+A` → `Ctrl+V` (붙여넣기 맨 앞에 **파일명·`100%`·빈 줄 3줄**이 딸려 오므로 `Ctrl+Home` → `Shift+↓`×3 → `Delete`)
3. `Ctrl+S` 저장 → 배포 → 배포 관리 → ✏️ 수정 → 버전 `새 버전` → 배포 (주소 유지)
4. 임시 `.txt`는 휴지통으로

## 알려진 사항 / 2단계 후보

- 시트의 날짜 칸은 Apps Script가 Date로 저장하므로 서버에서 `yyyy-MM-dd`로 정규화해 내려줍니다(`cellVal_`).
- 팝빌 실제 발행은 LinkID·SecretKey·공인인증서가 있어야 검증할 수 있습니다(현재 구조만 구현·미검증).
- 2단계 후보: 수정세금계산서 발행, 발행분 엑셀 내보내기, 거래처별 발행 통계, 팝빌 상태 동기화(국세청 전송 결과), 권한별 발행 한도.
