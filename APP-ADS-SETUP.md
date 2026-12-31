# app-ads.txt 설정 준비 안내 (픽셀너트 · PIXELNUT)

현재 Google AdMob 게시자 ID(`pub-xxxxxxxxxxxxxxxx`)가 아직 발급되지 않았으므로, 임의의 ID가 들어간 `app-ads.txt` 파일은 게시하지 않았습니다.

## 중요: GitHub Pages 도메인 루트 요건

Google Play 등록정보의 개발자 웹사이트가 `https://sillygold.github.io/Pixel/`인 경우, Google AdMob의 `app-ads.txt` 크롤러는 하위 경로(`/Pixel/`)를 제외하고 **호스트명 루트**인 아래 경로를 조회합니다.

- 크롤러 조회 URL: `https://sillygold.github.io/app-ads.txt`
- (`https://sillygold.github.io/Pixel/app-ads.txt` 경로만으로는 AdMob 자동 검증이 통과되지 않습니다.)

## AdMob 게시자 ID 발급 후 무료 설정 순서

1. [Google AdMob](https://admob.google.com)에서 **앱 → app-ads.txt → app-ads.txt 설정 방법**으로 이동해 개인화된 한 줄(예: `google.com, pub-<실제 16자리 게시자 ID>, DIRECT, f08c47fec0942fa0`)을 그대로 복사합니다.
2. GitHub 계정(`sillygold`)에 무료 사용자 사이트 저장소 **`sillygold/sillygold.github.io`**를 생성하고 GitHub Pages를 활성화합니다.
3. 해당 저장소 루트에 `app-ads.txt` 파일을 생성해 AdMob에서 복사한 문자열을 그대로 붙여넣고 커밋합니다.
4. 브라우저에서 `https://sillygold.github.io/app-ads.txt`가 로그인 없이 일반 텍스트로 열리는지 확인합니다.
5. Google Play Console **스토어 설정 → 스토어 등록정보 연락처 세부정보**에 개발자 웹사이트(`https://sillygold.github.io/Pixel/`)를 등록하고, AdMob에서 24시간 내 크롤링 및 검증 완료를 확인합니다.
