# Shake to Commit — 흔들어서 커밋 만들기

> 모바일에서 휴대폰을 흔들어 게이지를 100%까지 채우면 Conventional Commit 메시지를 만들어 주는 단일 HTML 미니 게임

**바로 플레이하기 (GitHub Pages): https://solomonno.github.io/shake-game/**

## 주요 기능

- **시총 규모별 빅테크 격파 연출**: 시총 규모 순서(`Meta 1.5조$` → `Amazon 2.1조$` → `Google 2.3조$` → `Microsoft 3.1조$` → `Apple 3.5조$`)로 각 단계마다 게이지를 100%까지 채우면 파편이 튀며 깨지는 연출과 함께 다음 단계로 진행되며, 시총이 클수록 내구도가 높아집니다.
- **모바일 흔들기 입력 (`DeviceMotionEvent`)**: 가속도 센서로 흔들기를 감지해 게이지를 채웁니다.
  - 아이폰(iOS 13+)에서는 **시작하기 (센서 허용)** 버튼을 누른 뒤 동작 센서 권한을 요청합니다.
- **권한 없음 / PC 환경 자동 대체 모드**: 모션 센서가 없거나 권한을 거부해도 **흔들기 대신 탭하기 (`Space`)** 버튼으로 동일하게 플레이할 수 있습니다.
- **진동 · 화면 효과 · 효과음**:
  - 안드로이드 브라우저에서는 진동(`navigator.vibrate`)이 함께 동작하며, 진동을 지원하지 않는 기기(iOS 등)에서도 카드 흔들림·게이지 펄스·컨페티 시각 효과와 Web Audio API 효과음(ON/OFF 가능)으로 피드백을 제공합니다.
- **커밋 메시지 생성 및 복사**: 게이지 100% 달성 시 타입별(`feat`, `fix`, `refactor`, `perf`, `style`, `docs`, `chore`) 커밋 메시지와 `git commit -m "..."` 명령어를 생성해 원클릭 복사할 수 있습니다.

## 프로젝트 구조

```text
shake-game/
├── index.html   # HTML · CSS · JavaScript가 모두 포함된 단일 실행 파일
└── README.md    # 프로젝트 안내 문서
```
