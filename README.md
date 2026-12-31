# 매일성경반 열기 (covenant-open-apk)

'언약의 대화' 미니앱의 **묵상 나눔** 아이콘을 눌렀을 때, 카카오톡의 **언약교회 매일성경반** 채팅방을 바로 열어 주는 안드로이드 도우미 앱입니다.

## 다운로드 페이지

**https://jinseog2.github.io/covenant-open-apk/**

| 폰 상태 | 이 주소를 눌렀을 때 |
| --- | --- |
| 앱이 설치되지 않음 | 다운로드 안내 페이지가 열림 → 큰 버튼으로 APK(약 822 KB · v1.0.3) 내려받기 |
| 앱이 설치됨 | '매일성경반 열기' 앱이 잡아 카카오톡 '언약교회 매일성경반' 채팅방으로 직행 |

- APK 직링크: `https://github.com/jinseog2/covenant-open-apk/releases/download/v1.0.3/covenant-open-debug.apk`
- 피클·카톡 안의 창에서 다운로드가 멈추면 페이지 위쪽 안내대로 **오른쪽 위 ⋮ → 브라우저에서 열기**(Chrome/삼성 인터넷/Brave)를 눌러 받으면 됩니다. 페이지에 `Chrome으로 열기` 보조 버튼도 있습니다.

## 이 앱이 하는 일

- 카카오톡(`com.kakao.talk`)을 실행하고, 켜 둔 접근성 서비스를 통해 채팅 목록·검색 화면에서 **'언약교회 매일성경반'** 방을 찾아 누릅니다.
- 접근성 서비스는 '매일성경반 열기' 버튼을 누른 뒤 **12초 동안만** 동작하고 스스로 꺼집니다.
- 그 밖의 화면·앱은 읽지 않고, 다른 채팅방을 열지 않습니다.

## 권한

- **권한 0개**: `INTERNET` 없음 · 위치 없음 · 저장소 없음 · 알림 없음. MacroDroid 같은 자동화 앱도 필요 없습니다.
- 이 앱은 네트워크를 전혀 사용하지 않으며, 기기 밖으로 어떤 정보도 보내지 않습니다.
- Manifest의 `<queries><package android:name="com.kakao.talk" /></queries>` 는 권한이 아니라 카카오톡 실행 인텐트를 얻기 위한 패키지 가시성 선언입니다.

## 설치와 설정 (처음 한 번만)

1. 위 다운로드 페이지의 큰 버튼(또는 Releases의 `covenant-open-debug.apk`)을 눌러 APK를 받아 설치합니다. (출처를 알 수 없는 앱 설치 허용이 필요할 수 있습니다.)
2. 앱을 열면 나오는 **접근성 설정 열기** 버튼을 눌러, 설정 → 접근성 → **매일성경반 열기** 서비스를 켭니다.
   - Android 13 이상에서 토글이 잠겨 보이면 **설정 → 앱 → 매일성경반 열기 → 오른쪽 위 ⋮ → 제한된 설정 허용**을 먼저 누른 뒤 다시 켜세요.
3. 이제 '언약의 대화'의 **묵상 나눔** 아이콘(또는 `https://jinseog2.github.io/covenant-open-apk/`)을 누르면, "앱으로 열기" 선택창에서 **매일성경반 열기 → 항상**을 고르면 곧바로 채팅방으로 들어갑니다. 홈 화면의 **매일성경반 열기** 아이콘으로도 열 수 있습니다.

## 기술 정보

- 패키지: `io.jinseog.covenantopen` · 버전 1.0.3 (versionCode 4)
- APK: `covenant-open-debug.apk` — 841,369 bytes (약 822 KB), sha256 `a0647f74ee2fc1ed3b7c096508c13808251d55fc59cf7dbfb0246cef1369b91c`
- minSdk 26 (Android 8.0) · targetSdk 35
- 서명: APK Signature Scheme v2 (Android Debug 키 — EP 출퇴근 자동과 같은 debug 키)
- 앱 링크: `https://jinseog2.github.io` + `pathPrefix /covenant-open-apk/` (`android:pathPrefix`) — 이 페이지 경로만 받고 다른 `jinseog2.github.io` 페이지는 가로채지 않습니다.
- 이 저장소에는 소스가 아니라 앱 설명 페이지(`index.html`, GitHub Pages)와 배포물(Releases의 `covenant-open-debug.apk`)이 있습니다.

## 변경 기록

- **v1.0.3** (2026-12-31): 방에 들어갔다가 톡방을 한 번 더 드나들던 버그 수정. 메인·검색 화면이 아닌 화면이 1.5초 넘게 이어질 때만 뒤로가기를 누르도록(0초 즉시 뒤로가기 제거) 하고, 방 안 판별을 넓힘(상단 머리글 20% 안에서 방 이름이 글자·설명 어디든 **포함**되면 제목으로 인정 + 메인·검색 화면이 아니면 왼쪽 위 뒤로가기 버튼만 보여도 방 안으로 인정). v1.0.2의 "한 번 누르고 끝"은 유지.
- **v1.0.2** (2026-12-31): 방을 연 직후(12초 안에) 뒤로 나오면 다시 방으로 들어가던 버그 수정. 방 목록·검색 결과에서 방을 누르는 순간 12초 깃발을 즉시 해제(한 번 누르고 끝). 이미 방 안인지 알아보는 판별에 접근성 설명(`desc`)의 방 이름도 포함.
- **v1.0.1** (2026-12-31): 묵상 나눔 링크를 GitHub Releases `.apk` 직링크에서 GitHub Pages 안내·다운로드 페이지로 변경(인앱 브라우저에서 다운로드가 멈추는 문제 대응). 앱 링크 규격 `jinseog2.github.io` + `pathPrefix /covenant-open-apk/`.
- **v1.0.0** (2026-12-31): 첫 배포. `github.com` 정확 경로(`android:path`) 링크.
