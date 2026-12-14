# HTML 행사 보고서 공식 출처 장부

2026년 12월 14일(Asia/Seoul) 기준. ‘인용 장’은 [목차](../TOC.md)에서 해당 문서를 직접 인용한 장을 가리킨다. 발행 일정과 지원 조건은 구글 문서를 따르고, 각 계정에서 무엇이 보였는지는 독자가 따로 확인한다.

## 드라이브에서 열고 검토하기

| 인용 장 | 본문에서 근거로 삼은 내용 | 출처 |
| --- | --- | --- |
| 00, 08, 10 | 2026년 12월 10일 웹용 대화형 HTML 미리보기를 발표했다. 격리된 환경에서 단일 파일을 표시하며 기존 공유 권한에 따라 댓글을 쓸 수 있다. 대상은 Workspace 고객과 개인 계정이다. 빠른 출시·예약 출시 도메인의 배포는 12월 8일부터 최대 15일이다. README의 배포 안내도 이 발표에 근거한다. | [Google Workspace Updates · Preview HTML files natively in Google Drive](https://workspaceupdates.googleblog.com/2026/12/preview-html-files-natively-in-google-drive.html) |
| 03, 05, 07, 08, 10, 11 | 웹용 드라이브에서 HTML은 대화형 미리보기로, Google 문서는 전용 편집기로 열린다. HTML의 그림·스타일·스크립트는 파일 안에 있어야 하며 상대 경로 파일과 외부 서버 자료는 불러오지 않는다. | [구글 드라이브 고객센터 · View & open files](https://support.google.com/drive/answer/2423485?hl=en) |
| 08 | 컴퓨터에서 Google 문서 형식으로의 업로드 변환을 설정할 수 있다. 같은 이름으로 올린 파일은 기존 항목의 새 버전이 될 수 있다. | [구글 드라이브 고객센터 · 파일 및 폴더 업로드](https://support.google.com/drive/answer/2424368?hl=ko) |
| 08 | 지원되는 변환 형식 표에 HTML이 Google 문서의 입력 형식으로 실려 있다. | [Google for Developers · Upload file data](https://developers.google.com/workspace/drive/api/guides/manage-uploads) |
| 09, 11 | 제한된 링크, 뷰어·댓글 작성자·편집자의 권한, 상위 폴더에서 상속받는 권한과 조직의 외부 공유 제한을 설명한다. | [구글 드라이브 고객센터 · 파일 및 폴더의 액세스 권한](https://support.google.com/drive/answer/7166529?hl=ko) |
| 11 | 업로드한 일반 파일은 해당 항목의 ‘더보기’에서 ‘파일 정보’, ‘버전 관리’, ‘새 버전 업로드’ 순으로 교체한다. 동료가 처음 받은 링크로 고친 값을 다시 읽는 절차는 이 책의 검토 방법이다. | [구글 드라이브 고객센터 · 활동 및 파일 버전 확인](https://support.google.com/drive/answer/2409045?hl=ko) |

## 표와 약도 읽기

| 인용 장 | 본문에서 근거로 삼은 내용 | 출처 |
| --- | --- | --- |
| 01, 02 | 표에 제목을 붙여 어떤 자료를 담고 있는지 식별하게 한다. | [W3C WAI · Caption & Summary](https://www.w3.org/WAI/tutorials/tables/caption-summary/) |
| 01, 02, 10 | 행과 열의 머리글을 각각 연결한다. 오후 참석 칸에서는 두 머리글이 값의 문맥을 제공한다. | [W3C WAI · Tables with Two Headers](https://www.w3.org/WAI/tutorials/tables/two-headers/) |
| 03 | 파일 이름 같은 상대 참조를 기준 URL에 대해 해석한다. 이 예제에서는 로컬 문서의 폴더가 그림을 찾는 출발점이 된다. | [MDN · Resolving relative references to a URL](https://developer.mozilla.org/en-US/docs/Web/API/URL_API/Resolving_relative_references) |
| 03, 04, 10 | 정보를 전달하는 그림의 대체 텍스트에는 문맥상 필요한 내용을 담는다. 약도에서는 입구와 접수대의 위치 관계가 그 내용이다. | [W3C WAI · Informative Images](https://www.w3.org/WAI/tutorials/images/informative/) |
| 04, 07 | 데이터 URL은 미디어 유형과 데이터를 주소 안에 넣을 수 있다. 예제는 이 형식으로 작은 PNG를 옮긴다. | [RFC 2397 · The “data” URL scheme, 2~3절](https://www.rfc-editor.org/rfc/rfc2397.html) |
| 04 | Base64는 3바이트씩 묶어 네 문자로 표현하며, 마지막 묶음의 길이에 따라 채움 문자를 쓴다. | [IETF · RFC 4648, 4절](https://datatracker.ietf.org/doc/html/rfc4648#section-4) |
| 04 | 파일 읽기가 끝나면 `FileReader.readAsDataURL()`의 결과로 접두어가 포함된 데이터 URL을 얻는다. | [MDN · FileReader.readAsDataURL()](https://developer.mozilla.org/en-US/docs/Web/API/FileReader/readAsDataURL) |

## 서식·회차 선택·로컬 검사

| 인용 장 | 본문에서 근거로 삼은 내용 | 출처 |
| --- | --- | --- |
| 05 | `style` 요소에 문서에 적용할 CSS 규칙을 직접 쓸 수 있다. | [WHATWG HTML · style 요소](https://html.spec.whatwg.org/multipage/semantics.html#the-style-element) |
| 05 | `text-align`으로 셀 안의 내용을 가로로 정렬한다. | [W3C CSS Text · text-align 속성](https://www.w3.org/TR/css-text-3/#text-align-property) |
| 05 | 색으로 구분하는 정보는 색 이외의 단서로도 전달해야 한다. 예제는 회차와 열 이름을 글로 남긴다. | [W3C WCAG 2.2 · Use of Color](https://www.w3.org/TR/WCAG22/#use-of-color) |
| 06 | `select`에 `option`을 두어 회차를 고른다. | [WHATWG HTML · select 요소](https://html.spec.whatwg.org/multipage/form-elements.html#the-select-element) |
| 06 | `label`의 `for`와 선택기의 `id`를 맞춰 입력 요소에 이름을 붙인다. | [W3C WAI · Labeling Controls](https://www.w3.org/WAI/tutorials/forms/labels/) |
| 06, 07 | `script` 요소 안에 동작을 직접 적을 수 있다. 예제는 문서 안에 회차 전환 코드를 둔다. | [WHATWG HTML · script 요소](https://html.spec.whatwg.org/multipage/scripting.html#the-script-element) |
| 07 | Chrome 개발자 도구의 Network 패널에서 캐시 사용을 끄고 오프라인 상태를 모의한다. | [Chrome for Developers · Network features reference](https://developer.chrome.com/docs/devtools/network/reference/) |

## 예제 값과 실습 판정

01장의 기준표는 가상 원자료다. 오전 신청 30명·참석 24명, 오후 신청 25명·참석 19명으로 정했다. 참석 연인원 43명은 두 회차의 참석 값으로 계산한다. 입구 안쪽 오른편에 접수대를 둔 약도도 실습을 위한 설정이다.

10~11장의 댓글은 일치와 불일치를 설명하는 예문이다. 독자는 초대받은 계정에서 본 파일, 실제로 읽은 행과 열, 위치 정보를 얻은 경로를 적는다. 새 버전의 반영 여부는 처음 받은 링크를 다시 열어 확인한다.
