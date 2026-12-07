# PowerShell

## 기본 환경

#### :white_check_mark: 버전과 자주 쓰는 명령

- Windows PowerShell과 PowerShell 7은 별개로 설치된다. PowerShell 7은 `pwsh`로 연다.

| 작업 | 명령 |
| --- | --- |
| PowerShell 7 버전 확인 | `pwsh -v` |
| 경로를 탐색기로 열기 | `ii "$env:USERPROFILE\.codex\skills"` |
| 현재 경로 이동 | `cd "$env:USERPROFILE\.codex\skills"` |
| 빈 파일 만들기 | `New-Item hello.java` |
| 파일 이름 또는 확장자 바꾸기 | `Rename-Item -LiteralPath "test.txt" -NewName "test.json"` |
| 현재 PATH에서 실행 파일 찾기 | `where.exe python` |
| 폴더 아래에서 파일 찾기 | `where.exe /R C:\ python.exe` |
| Windows 버전과 시스템 정보 확인 | `winver`, `Get-ComputerInfo` |
| 서비스와 작업 스케줄러 열기 | `services.msc`, `taskschd.msc` |

<br>

#### :white_check_mark: 종료 예약

- `shutdown.exe /s /t 7200`으로 2시간 뒤 종료를 예약한다. 시간 단위는 초다.
- 예약을 취소할 때는 `shutdown.exe /a`를 실행한다.

<br><br>

## WinGet으로 Windows 앱 설치하기

#### :white_check_mark: 경험

- MarkItDown을 설정하면서 Windows용 Python을 WinGet으로 설치했다. 설치 명령은 어느 폴더에서 실행하든 설치 프로그램의 기본 위치를 사용했다.
- VS Code에서 Python 실행 파일을 직접 지정할 때는 [VS Code](./VS%20Code.md)의 MarkItDown 절을 참고한다.

<br>

#### :white_check_mark: 패키지 검색, 설치, 업데이트

- WinGet은 Windows에서 프로그램을 검색하고 설치·업데이트하는 패키지 관리자다. `--id`는 패키지 ID, `--exact`는 정확히 일치하는 검색, `--source winget`은 사용할 소스를 지정한다.

  ```powershell
  winget search --id Microsoft.PowerShell --exact
  winget install --id Microsoft.PowerShell --exact --source winget
  winget upgrade --id Microsoft.PowerShell --exact --source winget

  winget install --id Python.Python.3.13 --exact
  ```

- 설치가 끝나면 새 PowerShell에서 `python --version`으로 확인한다. Python 3.13의 실행 파일 위치가 필요하면 `py -3.13 -c "import sys; print(sys.executable)"`을 사용한다.
- Windows 사용자 환경 변수 `Path`에는 `python.exe`가 들어 있는 **폴더 경로**를 넣는다.
- :airplane: [WinGet 공식 문서](https://learn.microsoft.com/en-us/windows/package-manager/winget/)
