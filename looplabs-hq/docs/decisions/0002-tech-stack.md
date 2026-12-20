# 0002 기술 스택 (2026-12-20)
- 결정: Expo(React Native) + TypeScript, 모노레포(apps/*, packages/*), 안드로이드·iOS 동시 출시.
- 이유: 코드 하나로 두 스토어 + 웹 체험판. 헬스 커넥트 등 네이티브 기능 가능. 빌드는 Expo 클라우드(EAS)라 맥 불필요.
- 공통 기반(packages/engine, packages/ui)은 다음 앱에서 재사용.
- 보류: 서버(Supabase)는 로그인·동기화가 필요해지는 2월에 도입.
