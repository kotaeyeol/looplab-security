# dorms-check 점검 리포트

- 앱: 루프랩 보안팀, 7일의 방어
- 주소: https://kotaeyeol.github.io/looplab-security/ 
- 스택: 정적 HTML
- 점검 트랙: security

> 이 리포트는 dorms-check(코치)의 자체 점검 결과입니다. 마크는 도름스가 공개 주소를 다시 확인해 발급합니다. 이 결과는 내부 기능까지 모두 안전하다는 뜻은 아닙니다.

## 보안 최소 점검

- 결과: 공개 화면 최소 점검 완료
- 확인 31건 · 미확인 5건 · 해당 없음 6건
- 점검 범위 밖의 내부 기능과 자료까지 안전하다는 뜻은 아닙니다.

### 보완하면 좋은 항목

- Content-Security-Policy: content-security-policy 보완 권장: 누락
- 클릭재킹 방어(X-Frame-Options / frame-ancestors): x-frame-options 보완 권장: X-Frame-Options와 CSP frame-ancestors 모두 없음
- X-Content-Type-Options: nosniff: x-content-type-options 보완 권장: 누락
- Referrer-Policy: referrer-policy 보완 권장: 누락
- Permissions-Policy: permissions-policy 보완 권장: 누락
- HTTPS 강제(HTTP→HTTPS 리다이렉트): HTTP 404
- CORS 설정: 와일드카드(*) 허용 — 공개 API면 무방, 인증 API면 위험
- 이용약관: 이용약관 페이지/링크 없음
- 헤더 설정 위치: 헤더 설정 파일에서 보안 헤더 설정을 못 찾음(라이브 관측을 우선 신뢰)
- 위험 코드 패턴(검토 후보): 검토가 필요한 위험 패턴 10건(문맥 확인 필요)
- 학교 자체점검표 운영 항목(참고): 코드에서 흔적을 찾지 못한 항목: 탈퇴·퇴직 계정 삭제 기능, 관리자 2단계 인증, 로그인 실패 제한(캡차·잠금), 오래 쓰지 않으면 자동 로그아웃, 접속·권한 변경 기록 보관, 요청 횟수 제한

### 확인하지 못한 항목

- 구버전 TLS 미사용: TLS 세부 버전은 별도로 측정하지 않았습니다.
- 개인정보처리방침: 받은 HTML과 확인한 주소에서 방침을 찾지 못했습니다. 앱 안 팝업이나 로그인 뒤 화면은 확인하지 않았습니다.
- 익명 접근 차단(Supabase RLS): 공개 응답에서 점검에 필요한 DB 주소와 공개 키를 찾지 못했습니다. 내부 데이터 접근 권한은 확인하지 않았습니다.
- 익명 접근 차단(Firebase 규칙): 공개 응답에서 Firebase 데이터베이스 주소를 찾지 못했습니다. 내부 접근 권한은 확인하지 않았습니다.
- 미인증 API 접근: 공개 응답에서 점검할 내부 API 경로를 찾지 못했습니다.

### 확인한 항목

- 공개 화면: 공개 HTTPS 응답과 받은 본문을 확인했습니다.
- Strict-Transport-Security: strict-transport-security 설정 확인
- 서버/프레임워크 버전 노출: x-powered-by 미노출(양호)
- SSL 인증서 유효: HTTPS 연결을 확인했습니다.
- 비공개 인증정보·민감 자료 노출: 확인한 본문과 경로에서 비공개 인증정보가 발견되지 않았습니다.
- 설정 파일 노출: 추가로 확인된 설정 자료가 없습니다.
- 소스맵 노출: 소스맵 참조 없음
- 에러 스택트레이스 노출: 스택트레이스 노출 없음
- Mixed Content: mixed content 없음
- 연락처: 연락처/문의 정보 있음
- 페이지 제목: <title> 있음
- 설명 메타: 설명 메타
- 모바일 viewport: viewport 메타
- Open Graph: Open Graph 태그
- canonical: canonical 링크
- 응답 속도: 응답 시간 415ms
- 문서 크기: 문서 크기 52KB
- 압축: 압축: gzip
- 하드코딩 시크릿: 하드코딩 시크릿 미검출
- 클라이언트 시크릿 노출: 클라 시크릿 노출 미검출

### 해당 없는 항목

- 쿠키 보안 플래그(HttpOnly/Secure): 응답에 쿠키 없음
- 누구나 쓸 수 있는 AI 키(공개 화면의 구글 키): 공개 화면에서 구글 API 키가 발견되지 않았습니다.
- 주민번호·비밀번호 평문 저장: Supabase 를 쓰지 않아 생략
- 로그인 없이 수정·삭제가 열린 DB 규칙: Supabase 를 쓰지 않아 생략
- 비밀번호 기준(8자 이상·문자 조합): Supabase 를 쓰지 않아 생략
- 업로드 용량·형식 제한: Supabase 를 쓰지 않아 생략

