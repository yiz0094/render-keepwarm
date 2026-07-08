# render-keepwarm

GitHub Actions 크론으로 Render 무료 서비스(네이버 데이터랩/스마트스토어 커넥터)의 `/healthz`를 5분마다 핑해서
15분 유휴 spin-down(콜드스타트 → 커넥터 "연결 문제")을 예방합니다.

- 공개 리포이므로 Actions 사용 무제한 무료.
- 핑 대상은 `/healthz`(비밀 아님) 뿐 — 비밀 경로/키는 포함하지 않음.
- 참고: 리포에 60일간 활동이 없으면 GitHub이 스케줄 워크플로우를 자동 비활성화함(그때 Actions 탭에서 Enable).
