# 사초 (Sacho) — 배포판

Mac 용 회의 받아쓰기·회의록 앱 **사초**의 배포 채널임. 앱 소스는 별도 비공개 저장소에 있고, 이 저장소는 **설치 파일과 업데이트 정보만** 담음.

| 항목 | 내용 |
|---|---|
| 내려받기 | [Releases](https://github.com/putchamoe/sacho-releases/releases/latest) 의 `Sacho-버전.dmg` |
| 지원 | Apple Silicon Mac (M1 이상), macOS 14 이상 |
| 상태 | 오픈 베타 · 한국어판 |

## 설치

1. `.dmg` 를 열고 사초를 「응용 프로그램」 폴더로 끌어다 놓음
2. 아직 Apple 공증 전이라 처음 한 번은 아래 명령을 터미널에서 실행 (인터넷에서 받은 표시 지우기)
   ```
   xattr -dr com.apple.quarantine /Applications/Sacho.app
   ```
3. 사초를 열고 첫 화면 안내에 따라 받아쓰기 모델 내려받기(약 1.6GB)

## 업데이트

새 버전이 나오면 앱 왼쪽 아래에 「새 버전 · 눌러서 설치」가 뜸. 누르면 받아서 다시 시작함 (녹음 중에는 설치 안 함). 각 업데이트 파일은 서명되어 있고, 서명 키는 배포자에게만 있음.
