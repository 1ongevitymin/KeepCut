### 프론트엔드 (Flutter) 실행 방법

KeepCut Android 앱입니다. 앱 사용 기록을 읽어야 하므로 **Android에서만** 동작합니다.

**1. 사전 준비**
- [Flutter SDK](https://docs.flutter.dev/get-started/install) 3.35.7 (`flutter --version`으로 확인)
- JDK 17
- Android Studio 또는 VS Code
- Android 10 이상 에뮬레이터 또는 실제 기기
- 백엔드가 실행 중이어야 합니다. ([Backend](../Backend/README.md))

**2. 의존성 설치**
```bash
cd KeepCut/Frontend/poc_app_usage
flutter pub get
```

**3. Firebase 설정**

Firebase 콘솔에서 패키지 이름 `com.example.poc_app_usage`로 Android 앱을 등록하고, 받은 `google-services.json`을 `android/app/` 폴더에 넣습니다. Authentication에서 **이메일/비밀번호** 로그인도 켜야 합니다. 백엔드의 비공개 키와 같은 Firebase 프로젝트를 사용하세요.

**4. 앱 실행**

서버 주소는 `API_URL`로 지정합니다.
```bash
# 에뮬레이터 (PC의 Docker Compose 서버)
flutter run --dart-define=API_URL=http://10.0.2.2:8000

# 실제 기기 (USB 디버깅 연결, PC와 같은 네트워크)
flutter run --dart-define=API_URL=http://PC의_IP주소:8000
```
- `10.0.2.2`는 에뮬레이터에서 PC를 가리키는 주소입니다.
- `API_URL`을 생략하면 `lib/config.dart`의 기본값(`http://10.0.2.2:57584`)을 사용합니다.
- minikube로 서버를 실행했다면 `minikube service backend-service --url`이 알려 준 포트를 사용하세요.

**5. 확인**
- 회원가입 → 사용 정보 접근 권한 허용 → 구독 서비스와 요금 선택 → **완료하기** → 메인 화면
- 하단 탭: 홈, 비용 분석, 만족도, What-If
- 구독 목록은 차트 화면 오른쪽 위 **목록편집**에서 바꿉니다. 목록에서 왼쪽으로 밀면 삭제됩니다.

**테스트, 코드 검사, 빌드**
```bash
flutter analyze
flutter test test/widgets
flutter build apk --debug
```

**CI (GitHub Actions)**

| 워크플로 | 하는 일 |
| --- | --- |
| `flutter_cod_analysis.yml` | 코드 분석 |
| `flutter_widgets_test.yml` | 위젯 테스트 |
| `flutter_test.yml` | `main`, `develop` 대상 포맷, 분석, 테스트, 디버그 APK 빌드 |
| `flutter_weekly_apk.yml` | 수동 실행으로 릴리스 APK 생성 |

`flutter_test.yml`과 `flutter_weekly_apk.yml`은 저장소 Secret `GOOGLE_SERVICES_JSON`이 필요합니다.
