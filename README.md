# 🐾 PawMate를 만들고 있습니다

**Flutter · Supabase**(PostgreSQL / RLS / Edge Functions)로
동네 기반 반려동물 산책·돌봄 매칭 & 커뮤니티 앱을 1인 개발 중입니다.

> 스키마 설계는 2026년 4월 말~5월에 먼저 했고, 그 산출물이
> [pmdb 의 0001~0016 설계 문서](https://github.com/seizeh/pmdb)(약 4,000줄)입니다 —
> 대응하는 마이그레이션 파일명이 `20260525…` 입니다.
> 이 계정은 6월에 공개용으로 열었습니다.

| 저장소 | 내용 |
|---|---|
| [pmdart](https://github.com/seizeh/pmdart) | Flutter 앱 — 스크린샷·아키텍처 다이어그램은 README 참고 |
| [pmdb](https://github.com/seizeh/pmdb) | Supabase 백엔드 — DB 마이그레이션 · RLS · Edge Functions · pgTAP 불변식 테스트 + CI |
| [pmlegal](https://github.com/seizeh/pmlegal) | 약관 · 개인정보처리방침 정본 |

주요 키워드: GPS 동네 인증, AI 반려동물 신원 인증(사진 실존 검증), 커스텀 전화 OTP 인증(JWT),
개인/업체 두 얼굴 계정, 실시간 채팅·푸시 딥링크, 네이버 지도 시설 탐색.

설계 결정과 그 대가는 [ADR 11건](https://github.com/seizeh/pmdart/tree/main/docs/adr)에 남겼습니다 —
공개 anon 키만으로 가능했던 관리자 권한상승, `create or replace` 가 삼킨 알림 필터,
컴파일은 되는데 런타임에 뜨는 웹 흰 화면처럼 **실제로 밟은 것** 위주로.
