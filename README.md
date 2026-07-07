# Asanagram Releases

Asana 댓글·태스크를 사람별 피드로 모아 보는 macOS 앱 **Asanagram**의 배포 저장소입니다.
서명·공증된 DMG와 Sparkle 자동 업데이트 feed를 호스팅합니다.

## 설치

### Homebrew (권장)

```bash
brew install --cask tedyway/tap/asanagram
```

### DMG 직접 설치

1. [Releases](https://github.com/tedyway/asanagram-releases/releases)에서 최신 버전 DMG 다운로드
2. DMG를 열고 `Asanagram.app`을 `Applications`로 드래그
3. 실행 후 Asana Personal Access Token(PAT) 연결 — 발급: https://app.asana.com/0/my-apps

모든 DMG는 Developer ID 서명 + Apple 공증을 거칩니다.

## 자동 업데이트

앱에 Sparkle이 내장되어 있어 새 버전이 나오면 앱 안에서 업데이트 알림을 받습니다
(`업데이트 확인…` 메뉴로 수동 확인도 가능). feed는 [`updates` 릴리스](https://github.com/tedyway/asanagram-releases/releases/tag/updates)에 호스팅됩니다.

## 보안·프라이버시

- local-first: Asana PAT는 기기 Keychain(iCloud Keychain)에만 저장, 별도 서버 없음
- 앱은 PAT 권한으로 접근 가능한 Asana 데이터만 읽으며, 좋아요·완료·댓글 전송 등
  명시적으로 누른 액션만 Asana에 반영
