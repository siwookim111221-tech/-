# MOODIFY

개인 음악 취향 발견용 정적 웹사이트입니다.

## 파일
- `index.html`: 홈페이지 전체(스타일과 기능 포함)
- `vercel.json`: Vercel 정적 배포 설정

## Vercel 배포 방법 (아이폰에서도 가능)
1. 이 ZIP 파일을 컴퓨터에 내려받아 압축을 풉니다.
2. https://vercel.com 에서 계정을 만들거나 로그인합니다.
3. Vercel 대시보드에서 **Add New → Project**를 선택합니다.
4. GitHub 저장소를 연결하거나, Vercel CLI를 사용해 이 폴더를 배포합니다.
5. 프레임워크는 **Other**, Build Command는 비워 두고, Output Directory는 `.`로 설정합니다.
6. 배포가 완료되면 Vercel이 실제 접속 주소(예: `프로젝트명.vercel.app`)를 발급합니다.

## GitHub를 이용한 쉬운 배포
1. GitHub에 새 저장소를 만듭니다.
2. `index.html`, `vercel.json`, `README.md`를 저장소 루트에 업로드합니다.
3. Vercel에서 해당 GitHub 저장소를 Import하고 Deploy를 누릅니다.

## 현재 기능과 제한
- 기분/장르별 추천 목록 필터
- 랜덤 추천
- 하트 저장 및 브라우저 로컬 저장소(localStorage)
- 모바일/아이폰 화면 대응

현재 추천 곡 목록은 예시 데이터이며, 앱에서 음원을 재생하거나 Apple Music 계정에 연결하지 않습니다.
Apple Music 연동은 별도의 인증(OAuth/MusicKit), 사용자 동의, 개발자 설정 및 서버 측 구성이 필요합니다.
