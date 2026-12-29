# TR-49 비공식 한국어 패치

**Steam Windows 64비트판 1.1.4 · 빌드 21954443 · 패치 ko19**

게임 화면과 자막을 한국어로 바꿉니다. 음성은 영어로 유지되며, 설치 후 별도로 언어를 선택할 필요가 없습니다.

[**한국어 패치 ZIP 다운로드**](https://github.com/yoodong724/tr-49-ko/releases/download/v1.1.4-ko19/TR-49_KoreanPatch_1.1.4_21954443_ko19.zip) · [SHA-256 체크섬](https://github.com/yoodong724/tr-49-ko/releases/download/v1.1.4-ko19/TR-49_KoreanPatch_1.1.4_21954443_ko19.zip.sha256) · [릴리스 안내](https://github.com/yoodong724/tr-49-ko/releases/tag/v1.1.4-ko19)

릴리스의 **Assets**에서 `TR-49_KoreanPatch_1.1.4_21954443_ko19.zip`을 받으세요. GitHub가 자동으로 만드는 `Source code` 파일에는 설치 프로그램이 없습니다.

## 설치 전

- 게임을 종료하세요. 이 패치는 위 빌드의 수정되지 않은 원본에서만 사용할 수 있습니다.
- **이전 패치가 설치돼 있다면** 기존 `KoreanPatch\restore.cmd`로 먼저 복구하세요. 복구 완료 후 기존 폴더를 옮기고 새 패치를 설치하세요.
- Windows PowerShell 5.1과 게임이 있는 드라이브에 약 2GB의 여유 공간이 필요합니다. 진행 중인 게임이 있다면 `%APPDATA%\Godot\app_userdata\TR-49` 폴더를 따로 백업하세요.

## 설치

1. Steam 라이브러리에서 TR-49의 로컬 파일을 엽니다.
2. 다운로드한 ZIP을 풀고 `KoreanPatch` 폴더를 통째로 `TR-49.exe` 옆에 놓습니다.
3. `KoreanPatch\install.cmd`를 실행합니다. 안내를 읽고 동의하면 `Y`를 입력합니다.
4. `Installation completed.`가 표시되면 창을 닫고 Steam에서 게임을 실행합니다.

설치 중에는 작업 창을 닫지 마세요. **설치 후에도 `KoreanPatch` 폴더를 그대로 두세요.** 복구에 필요한 원본 백업이 들어 있습니다.

## 플레이 안내

- 기계의 코드는 영문 두 글자와 숫자 두 자리로 입력합니다. 첫 숫자가 0이면 그대로 입력하세요.
- 원형 입력판을 열면 카드가 잠시 작아져 본문과 잠금 안내가 보입니다. 입력을 마치거나 `Esc`로 취소하면 원래 크기로 돌아옵니다.
- 숫자판이 열린 채 메뉴를 부르면 위아래 숫자 버튼 일부가 화면 밖으로 나갈 수 있습니다. 입력을 취소한 뒤 메뉴를 열면 피할 수 있습니다.

## 복구와 업데이트

게임을 종료하고 `KoreanPatch\restore.cmd`를 실행하세요. 동의하면 `Y`를 입력합니다. `Restore and backup cleanup completed.`가 표시되면 영어로 돌아갑니다.

게임 업데이트 전에는 먼저 패치를 복구하세요. 빌드나 해시가 다르다는 메시지가 나오면 설치를 중단하고 게임 버전을 확인하세요. 문제 해결 방법은 ZIP 안의 `KoreanPatch\README.ko.txt`에 있습니다.

## ZIP 확인

```text
7f9cd455cae8f0841ca7cccfcbeeb6efd4885bfa9fdc28daa9c1eeb6a4adf466  TR-49_KoreanPatch_1.1.4_21954443_ko19.zip
```
