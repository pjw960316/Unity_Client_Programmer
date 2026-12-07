# VS Code

## Markdown 작성과 미리 보기

#### :white_check_mark: 문서 형식

- 문단 안에서 줄을 바꿀 때는 `<br>`을 쓴다. 큰 주제 사이에는 `<br><br>`을 둔다.
- 굵게는 `**내용**`, 밑줄은 `<ins>내용</ins>`, 인용은 `>`으로 표시한다.
- 링크는 `:airplane: [링크 제목](주소)` 형식으로 적는다. 글자 색상은 쓰지 않는다.
- 들여쓰기를 한 단계 줄일 때는 `Shift+Tab`을 쓴다.
- :airplane: [GitHub Markdown 사용법](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

<br>

#### :white_check_mark: 이미지와 코드 블록

- 캡처를 붙여넣어 생긴 이미지 파일은 내용에 맞는 이름으로 바꿔 `capture` 폴더에 둔다. Markdown에서 `![설명](./capture/파일명.png)`으로 연결한다.
- 긴 코드 예제는 `<details>`와 `<summary>`로 접는다. `</summary>` 아래와 `</details>` 앞에 빈 줄을 둔다.

  ~~~markdown
  <details>
    <summary>코드 보기</summary>

  ```csharp
  // 코드
  ```

  </details>
  ~~~

<br><br>

## Markdown을 PDF로 내보내기

#### :white_check_mark: Markdown PDF

- 확장 ID는 `yzane.markdown-pdf`다.
- Markdown 파일을 연 뒤 `Ctrl+Shift+P`에서 `Markdown PDF: Export (pdf)`를 실행한다.
- 인쇄할 때 다음 페이지에서 시작할 부분 앞에 `<div style="page-break-after: always;"></div>`를 넣는다.
- :airplane: [Markdown PDF](https://marketplace.visualstudio.com/items?itemName=yzane.markdown-pdf)

<br>

#### :white_check_mark: 표와 PDF용 CSS

- 표 데이터는 Markdown 표로 작성해 내보낸다. 표의 모양은 `markdown-pdf.styles`에 등록한 CSS에서 조절한다.
- CSS를 Markdown 파일 옆에 둘 때는 `settings.json`에 아래처럼 설정할 수 있다.

  ```json
  {
    "markdown-pdf.styles": ["markdown_pdf.css"],
    "markdown-pdf.stylesRelativePathFile": true
  }
  ```

<br><br>

## PDF를 Markdown으로 바꾸기

#### :white_check_mark: 경험

- 대학 노트를 PDF로만 보관할 때는 GitHub에서 자주 열어보거나 내용을 고치기 어려웠다. PDF를 Markdown으로 바꿔 두니 필요한 절을 찾아 다시 읽고 바로 정리할 수 있었다.
- PDF를 이미 VS Code에서 열어보므로 같은 편집기에서 변환하고 결과도 손볼 수 있도록 MarkItDown 확장을 사용한다.

<br>

#### :white_check_mark: MarkItDown

- `Ctrl+Shift+X`에서 `@id:bioinfo.markitdown-vscode`를 검색해 설치한다.
- VS Code 탐색기에서 PDF를 우클릭하고 `MarkItDown: Convert to Markdown`을 실행한다. 기본 설정에서는 원본 옆에 `.md`가 생긴다.
- 첫 실행 때 확장이 Python 가상 환경을 만들고 변환 패키지를 설치한다. Windows용 Python 설치는 [PowerShell](./PowerShell.md)의 WinGet 절을 참고한다.
- 변환 후 제목, 강의 순서, 표로 잘못 잡힌 문장을 확인한다. 글자 층이 없는 스캔 PDF에는 OCR이 필요하다.
- :airplane: [MarkItDown for VS Code](https://marketplace.visualstudio.com/items?itemName=bioinfo.markitdown-vscode)

<br>

#### :pushpin: Windows에서 변환이 막혔을 때

- `Python was not found on PATH`가 뜨면 `Ctrl+,`의 사용자 설정에서 `markitdown.pythonPath`에 `python.exe`까지 포함한 전체 경로를 넣는다. 입력 후 `MarkItDown: Rebuild Environment`를 실행한다.
- `onnxruntime_pybind11_state` DLL 오류가 뜨면 VC++ 런타임 설치 상태를 확인한다. 이 PC에서는 `MSVCP140.dll`과 `MSVCP140_1.dll`을 불러오지 못했다. PowerShell에서 아래 명령으로 x64 런타임을 설치한 뒤 VS Code를 다시 연다.

  ```powershell
  winget install --id "Microsoft.VCRedist.2015+.x64" --exact
  ```

- KarthikDasari의 `PDF to Markdown` 확장에서는 정상 PDF로도 `Please verify it is a valid PDF` 오류가 재현됐다. 당시 원인은 Windows에서 확장의 PDF 처리 모듈 경로를 불러오는 과정에 있었다.
- :airplane: [Microsoft Visual C++ 런타임 다운로드](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/)
