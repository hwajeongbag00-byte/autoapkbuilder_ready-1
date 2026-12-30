# AutoApkBuilder (Android GitHub Build Project)

이 ZIP은 **AutoApkBuilder 앱 자체**를 GitHub Actions에서 바로 APK로 빌드할 수 있도록 구성된 안드로이드 프로젝트입니다.

## 빌드 방법 (GitHub Actions)
1. 이 ZIP의 압축을 풀어 GitHub 저장소(`main` 브랜치)에 업로드하거나, 앱의 Termux 명령어로 푸시하세요.
2. 저장소의 **Actions** 탭에서 `Android Auto Build` 워크플로우가 자동 실행됩니다.
3. 빌드가 완료되면 **Artifacts**(`app-debug-apk`) 또는 **Releases**(`latest`)에서 `autoapkbuilder.apk`를 다운로드해 설치하세요.

## 포함 구성
- `.github/workflows/android_build.yml` (JDK 21 · Gradle 8.7 · SDK 라이선스 자동 동의 · 디버그 서명 키 캐시)
- `app/src/main/java/com/autoapkbuilder/app/MainActivity.java` (WebView · PNG/ZIP 파일 선택기 · 클립보드/다운로드 브리지)
- `app/src/main/assets/index.html` (AutoApkBuilder 오프라인 앱 본체 — 미리보기와 동일한 화면·기능)
- `app/src/main/res/` (적용된 내 폰 사진 또는 기본 앱 아이콘 14종)

> 참고: 이전에 다른 서명 키로 빌드된 구버전 앱이 폰에 설치되어 있다면 최초 1회 기존 앱을 삭제한 뒤 설치해 주세요. 이후 빌드부터는 동일한 디버그 키가 캐시되어 덮어쓰기 업데이트가 가능합니다.
