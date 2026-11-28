# 🧾 (주)제이비지종합건설 전자세금계산서 ERP — 1단계

PC 사용 기준의 전자세금계산서 발행·거래처 관리 웹앱입니다.
화면(GitHub Pages) + 서버(Google Apps Script) + DB(Google 스프레드시트)로 나뉘며,
기존 `작업사진 등록 웹앱`(`projects/work-photo-web/`)과 **시트·드라이브·스크립트를 공유하지 않는 독립 프로젝트**입니다.

## 주소

| 구분 | 주소 |
| --- | --- |
| 화면 (GitHub Pages) | https://ipcmaker-art.github.io/tax-invoice-erp/ |
| API (Apps Script 웹앱) | `api_url.txt` 참고 |
| 저장소 | https://github.com/ipcmaker-art/tax-invoice-erp |
| DB 시트 | `제이비지_세금계산서_ERP_DB` (ipcmaker@gmail.com 드라이브) |

## 폴더

```
src/Code.template.gs   백엔드 원본 (Apps Script 에 붙여넣는 코드의 템플릿)
src/index.html         화면 원본 (__API_URL__ 자리에 API 주소가 들어간다)
seed_clients.json      초기 거래처 58건 (첨부 엑셀에서 추출)
build.py               Code.gs + dist/index.html 생성기
Code.gs                build.py 산출물 (Apps Script 편집기에 넣는 파일)
dist/index.html        build.py 산출물 (GitHub Pages 에 올리는 파일)
test/api_test.py       라이브 API 통합 테스트
```

## 빌드

```bash
python3 build.py --url "https://script.google.com/macros/s/…/exec"
```

## DB 구조 (시트 탭)

| 탭 | 내용 |
| --- | --- |
| `거래처` | ID·거래처명·그룹명·사업자번호·대표자·담당자1/2·가격등급·할인율·결제방법·부가세·외상잔액·전화·휴대전화·팩스·이메일·담당직원·최근거래일·우편번호·주소·메모·업태·종목·등록일·등록일시 |
| `발행내역` | ID·계산서번호·작성일자·영수청구·공급자 8항목·공급받는자 8항목·품목JSON·품목요약·공급가액·세액·합계·비고·상태·팝빌관리번호·발행자·발행일시·취소일시·취소자·메시지 |
| `회사정보` | 항목/값 (공급자 정보 10개) |
| `직원` | ID·이름·비밀번호해시(SHA-256)·권한·상태·등록일시·최근로그인·메모 |
| `설정` | LinkID·SecretKey·모드·팝빌 사업자번호·인증서 상태·예치금 캐시 |
| `로그` | 일시·사용자·동작·대상·내용 (감사용) |

## 권한

| 권한 | 가능한 일 |
| --- | --- |
| 최고관리자 | 전부 + 직원 관리 + 팝빌 연동 설정 + 전체 세션 끊기 |
| 경리 | 발행·취소·거래처 관리(등록/수정/삭제/CSV)·우리회사 정보 |
| 직원 | 발행, 내역 조회, 거래처 조회 |

초기 계정: `손춘목 / 3653a*!`, `천재 / 1004a*!` (둘 다 최고관리자, 첫 로그인 뒤 변경 권장)
비밀번호 5회 오류 시 10분 잠금. 세션은 로그아웃 전까지 유지된다.

## 팝빌 연동

- 미연동 상태에서는 **테스트발행**으로 시트에만 기록되고 국세청으로 전송되지 않는다.
- `⚙️ 팝빌 연동 설정`에 LinkID·SecretKey·모드(테스트/운영)를 저장하면
  `RegistIssue`(발행) / `CancelIssue`(취소) / `GetBalance`(예치금) / `GetChargeURL`(충전) / `GetCertURL`(인증서) 를 호출한다.
- SecretKey는 저장 후 화면에 다시 나오지 않는다(끝 4자리만 표시).

## 배포 절차 (Apps Script)

1. https://script.google.com 에서 새 프로젝트 → 이름 `제이비지 전자세금계산서 ERP`
2. `Code.gs` 전체를 편집기에 붙여넣고 저장
3. 배포 → 새 배포 → 유형 `웹 앱`, 실행 계정 `나`, 액세스 `모든 사용자` → 액세스 승인 → 배포
4. `/exec` 주소를 `python3 build.py --url <주소>` 로 넣고 `dist/index.html` 을 저장소에 푸시
5. 웹앱 주소로 `{"action":"init"}` POST → 시트 생성·초기 거래처 58건·초기 직원 2명 등록

## 테스트

```bash
python3 test/api_test.py
```
