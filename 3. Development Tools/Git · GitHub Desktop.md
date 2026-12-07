# Git · GitHub Desktop

## 저장소와 터미널

#### :white_check_mark: 로컬로 복제하기

- PowerShell 또는 Git Bash에서 저장소를 받을 상위 폴더를 열고 `git clone <저장소 URL>`을 실행한다. 현재 위치 아래에 저장소 폴더가 생긴다.
- PowerShell에서 `git --version`으로 Git을 확인할 수 있다. Git Bash용 명령이나 예제를 그대로 실행할 때는 Git Bash에서 연다.

<br>

#### :white_check_mark: GitHub Desktop에서 터미널 열기

- Windows에서 `File → Options → Integrations`로 가서 사용할 셸을 고른다. Git Bash를 쓰려면 Git for Windows를 설치한 뒤 셸을 Git Bash로 설정한다.
- 저장소를 선택하고 `Ctrl`과 백틱 키를 누르면 해당 저장소 폴더에서 셸이 열린다.
- GitHub Mobile에서 저장소의 APK 파일을 열어 받았을 때는 `View raw`를 사용했다.
- :airplane: [GitHub Desktop 기본 설정](https://docs.github.com/en/desktop/configuring-and-customizing-github-desktop/configuring-basic-settings-in-github-desktop)
- :airplane: [Git 시작하기](https://docs.github.com/en/get-started/learning-to-code/getting-started-with-git)

<br>

#### :pushpin: index.lock이 남아 있을 때

- Git 작업이 진행 중이면 끝날 때까지 기다린다. 작업이 중단된 뒤 잠금 파일만 남았다면 `git rev-parse --git-path index.lock`으로 대상 저장소의 파일을 확인하고 그 잠금 파일만 삭제한다.

<br><br>

## 줄바꿈과 대용량 파일

#### :white_check_mark: .gitattributes로 줄바꿈 맞추기

- `CRLF`(`\r\n`)와 `LF`(`\n`)는 텍스트의 줄 끝을 표시하는 방식이다. 저장소 루트의 `.gitattributes`로 파일 유형별 줄바꿈을 맞추면 환경 차이에서 생기는 불필요한 diff를 줄일 수 있다.
- 아래는 Unity 프로젝트에서 쓰던 설정이다. 소스와 Markdown 등은 작업 폴더에서도 LF로 맞추고, Windows 배치 파일에는 CRLF를 적용한다.

  ```gitattributes
  * text=auto
  *.cs text eol=lf
  *.json text eol=lf
  *.xml text eol=lf
  *.md text eol=lf
  *.shader text eol=lf
  *.asmdef text eol=lf
  *.bat text eol=crlf
  *.apk filter=lfs diff=lfs merge=lfs -text
  ```

- :airplane: [Git 줄바꿈 설정](https://docs.github.com/en/get-started/git-basics/configuring-git-to-handle-line-endings)

<br>

#### :white_check_mark: Git LFS

- 위 설정의 APK는 Git LFS에 맡기고 줄바꿈 변환을 적용하지 않는다. Git 저장소에는 큰 파일을 가리키는 포인터가 들어가고, 실제 파일은 LFS에 저장된다.
- :airplane: [Git LFS 설정](https://docs.github.com/en/repositories/working-with-files/managing-large-files/configuring-git-large-file-storage)
