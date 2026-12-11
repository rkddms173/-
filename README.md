# SeSAC 도봉캠퍼스 대시보드
## 배포
1. 이 폴더를 비공개 GitHub 저장소에 올리고 Vercel에서 Import Project. Framework Preset은 Other, 별도 빌드 명령 없음.
2. Google Cloud에서 Sheets API를 활성화하고 서비스 계정을 만든다. 기관 보안정책상 허용되는 경우에만 서비스 계정 키를 발급한다.
3. 기존 모집 및 선발 구글 시트 두 개를 서비스 계정 이메일에 **뷰어**로 공유한다. 공개 링크 공유는 필요 없다.
4. Vercel 프로젝트 Settings → Environment Variables에서 `.env.example`의 6개 항목을 설정한다. GOOGLE_PRIVATE_KEY는 서비스 계정 JSON의 private_key 값이며 저장소에 넣지 않는다. DASHBOARD_PASSWORD는 길고 무작위인 비밀번호를 사용한다.
5. RECRUIT_SHEET_ID는 1_pTIE5cIGLq-XEhpHZA2d9PXU0JNSiG30vBkWRAji98, SELECTION_SHEET_ID는 1agZD3reTQxkXO1m5vm7NXtu_W9cyEdZA9zDfgn62A7Y. 실제 운영에서는 기관 승인 및 접근 제어 확인 후 사용한다.
6. 재배포하고 URL 접속 → 브라우저 인증창에 DASHBOARD_USER / DASHBOARD_PASSWORD 입력 → 시트 새로고침. API 인증이 없으면 데이터를 반환하지 않는다. 정적 화면에는 실제 집계가 포함되지 않는다. 가능하다면 Vercel Deployment Protection/기관 SSO를 추가한다. 공용 계정 인증은 개인별 감사 기록이나 권한 관리 기능을 제공하지 않는다.

## 읽기 구조
- 모집 현황판 A7:K16 (최신 날짜 및 6개 과정별 누적 수치)
- 선발 현황 A14:K20 (2차 추가 선발 대시보드)
- 과정 번호로 일치 검증, 범위 구조가 바뀌면 실패 처리. 원본 수정 없음.
- 선발 정원과 모집 정원을 구분. 남은 충원은 과정별 max(0, 선발정원-납부완료)의 합. 면접합격 미입력은 잠정 집계. 선발 결과 입력일이 별도 셀에 없으므로 실시간 조회시 입력일 미확인 표시. 2차 자소서 값은 선발 시트 연동 수식의 값이며 원본 연동 지연 가능.
- 모집 보고 전일 증감은 원본 시트의 증감값 사용. 복사 전 메시지 편집 가능.
- 신청 합계는 과정 단위로 중복 지원을 포함할 수 있음. 개인정보 행은 조회하지 않음.

## 검증
`npm test`로 데이터 변환 및 정원 합계 확인. 실제 Google API 및 Vercel 배포는 계정/키 미설정으로 미검증. 기관 내부 집계이므로 무단 외부 배포 금지. HTML 미리보기는 별도 파일이며 실제 집계 스냅샷을 포함하므로 공개 저장소에 올리지 않는다.
