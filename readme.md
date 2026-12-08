# 360도 촬영 키오스크 v2

> 이벤트 부스용 360도 회전 촬영 시스템. 회전 암에 단 스마트폰으로 참여자를 촬영하고, 편집한 영상을 QR 코드로 전달합니다.

<p align="center">
  <img src="docs/images/demo/kiosk-front.png" alt="키오스크 정면" width="360">
</p>

<br>

## 구성

| 구성 요소 | 역할 |
| --- | --- |
| **안드로이드 앱**<br>`mobile_app/` | 회전 암의 폰에서 녹화<br>제어 신호를 받는 WebSocket 서버(:8080), 영상 파일 서버(:8081) |
| **PC 앱**<br>`electron/` | 키오스크 화면, 촬영 제어, 영상 편집(FFmpeg), 업로드, QR 표시 |
| **Cloudflare R2** | 편집 영상 저장소. QR이 이 주소를 가리킵니다 |

폰과 PC는 같은 네트워크에 있어야 합니다.

```mermaid
flowchart LR
    PC[PC 앱] -- 촬영 신호 --> A[안드로이드 앱]
    A -- 원본 영상 --> PC
    PC -- 편집 영상 --> R2[(Cloudflare R2)]
    R2 -- QR 링크 --> U([참여자 폰])
```

<br>

## 흐름

1. 진행자가 **촬영 시작** → 카운트다운
2. 폰이 18초 녹화 후 PC로 원본 전송
3. PC가 바로 편집을 시작하고, 그동안 원본 미리보기를 보여 줌 → **완성** 또는 **다시 찍기**
4. 편집 영상을 R2에 업로드 → 화면에 QR 표시
5. 참여자가 QR로 영상 열람, 저장. 120초 뒤 자동으로 처음 화면으로

영상은 PC의 저장 폴더에도 날짜별로 남습니다.

<br>

## 화면

<table>
  <tr>
    <td align="center" width="33%"><img src="docs/images/screens/v2-home.png" alt="홈" width="220"><br><br><b>홈</b></td>
    <td align="center" width="33%"><img src="docs/images/screens/v2-recording.png" alt="촬영 중" width="220"><br><br><b>촬영 중</b></td>
    <td align="center" width="33%"><img src="docs/images/screens/v2-settings.png" alt="설정" width="220"><br><br><b>관리자 설정</b></td>
  </tr>
</table>

<br>

## 실행

```bash
cd electron
npm install
npm start           # 개발 모드
npm run make        # 설치 파일 빌드
```

**FFmpeg**<br>
실행 파일은 용량이 커서 저장소에 넣지 않았습니다. [FFmpeg Windows 빌드](https://www.gyan.dev/ffmpeg/builds/)에서 받은 `ffmpeg.exe`를 `electron/src/exe/ffmpeg/ffmpeg.exe`에 두고 실행합니다.

**안드로이드 앱**<br>
`mobile_app/`을 Android Studio로 열어 빌드합니다.

**처음 실행할 때**<br>
홈 화면 우측 하단 **설정**에서 폰 IP와 R2 정보를 입력하고, **네트워크 테스트**로 환경을 확인하세요. 설정 파일(`KEY=VALUE`)로 한 번에 불러올 수도 있습니다.

<br>

## 라이선스

MIT License. 작성자: 김승섭 (sub9707)
