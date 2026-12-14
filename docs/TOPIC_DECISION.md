# 구글 드라이브에서 함께 검토하는 HTML 행사 보고서

**선정 주제**는 행사 운영자가 참석 현황표와 그림을 HTML 파일 하나에 담아 구글 드라이브에서 동료와 검토하는 방법이다. 독자가 답할 질문은 “내 컴퓨터에서 보이던 그림과 회차별 참석 인원이 동료가 연 링크에서도 그대로 보이는가?”다.

**기준일은 2026년 12월 14일(Asia/Seoul)**이다. 12월 1일부터 14일까지 양 끝 날짜를 포함해 14일간의 공식 발표를 비교했다. 아래 날짜는 각 원문에 표시된 발표일이나 게시일이다.

## 후보 세 가지

| 후보 | 날짜가 확인된 공식 제품 발표 | 같은 기간에 관찰한 별도 관심 신호 | 독자가 확인할 수 있는 결과 |
| --- | --- | --- | --- |
| **구글 드라이브에서 HTML 보고서 검토** | 12월 10일, 구글은 드라이브 웹에서 HTML 파일을 대화형 페이지로 미리 볼 수 있다고 발표했다. 이미지·스타일·스크립트는 모두 파일 안에 들어 있어야 한다. 개인 구글 계정과 Workspace 고객을 대상으로 12월 8일부터 최대 15일에 걸쳐 배포한다. [구글 드라이브 공식 발표](https://workspaceupdates.googleblog.com/2026/12/preview-html-files-natively-in-google-drive.html) | 12월 13일, 한국어 매체 리얼유즈는 HTML 옆에 이미지 파일을 함께 올려도 그림이 빠지는 사례를 들어, 자료를 받은 계정에서 화면을 점검하는 방법을 설명했다. [리얼유즈 가이드](https://www.realuse.kr/google-drive-html-preview-missing-images/) | 검토자가 공유 링크를 열어 회차를 바꾸고, 그림과 표의 인원을 원자료와 대조한다. |
| **엑셀과 구글 시트 사이에서 산점도 보존** | 12월 2일, 구글은 시트에서 직선·곡선이 있는 산점도를 만들고 엑셀 파일을 가져오거나 내보낼 때 계열별 선과 점의 모양을 유지하는 기능을 발표했다. [구글 시트 공식 발표](https://workspaceupdates.googleblog.com/2026/12/create-and-import-scatter-charts-with-straight-and-smooth-lines-in-Google-Sheets.html) | 12월 3일, 독립 기술 채널 BrenTech가 엑셀 산점도를 시트로 옮길 때 달라지는 점을 주제로 영상을 게시했다. [BrenTech 영상](https://www.youtube.com/watch?v=QJMYdq2kjl4) | 같은 측정표를 엑셀에서 시트로 가져왔다가 다시 내보내고, 관측점을 잇는 선과 계열별 표식이 원본과 일치하는지 대조한다. |
| **Aurora PostgreSQL 브랜치에서 데이터 변경 예행연습** | 12월 2일, AWS는 운영 데이터와 격리된 복사본에서 변경을 시험하는 브랜치 기능을 프리뷰로 발표했다. 대상은 Aurora PostgreSQL 17 이상이며 오하이오·프랑크푸르트·뭄바이 리전에서 제공한다. [AWS 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/) | 12월 4일, Classmethod 엔지니어가 샘플 데이터로 브랜치를 만들고 열 추가와 행 변경 후 원본에 영향이 있었는지 대조한 과정을 공개했다. [DevelopersIO 실습 기록](https://dev.classmethod.jp/articles/aurora-postgresql-database-branching/) | 데이터베이스 운영자는 변경 전후의 행과 열을 비교할 수 있다. 실습에는 지원 리전의 클러스터와 접근 권한이 필요하다. |

## HTML 행사 보고서를 고른 이유

행사 담당자가 보고서와 행사장 그림을 같은 폴더에 저장하면 자기 컴퓨터에서는 둘이 한 페이지처럼 보일 수 있다. 드라이브의 미리보기는 옆 파일을 불러오지 않으므로, 작성자가 본 화면만으로는 동료에게 무엇이 전달됐는지 알기 어렵다. 별도 제작자가 HTML을 넣으면 외부 이미지나 스타일 참조를 찾아주는 점검 도구까지 공개했다. 한국어 가이드와 이 도구에서 같은 전달 문제를 확인했다. [드라이브 공식 동작 설명](https://workspaceupdates.googleblog.com/2026/12/preview-html-files-natively-in-google-drive.html) · [Stacktree의 HTML 점검 도구](https://stacktr.ee/google-drive-html-preview)

책의 실습은 **가상의 행사 집계표, 그림 한 장, 회차 선택 기능**으로 범위를 잡는다. 독자는 그림을 따로 둔 초안과 파일 안에 넣은 수정본을 비교한다. 마지막에는 댓글 권한을 받은 동료가 공유 링크에서 그림을 보고, 한 회차의 표시 인원을 원자료와 맞춰 본 뒤 해당 수치를 댓글로 남긴다. 배포 기간에는 먼저 수신 계정에 HTML 미리보기가 제공됐는지 확인해야 그림 누락과 기능 적용 시차를 구분할 수 있다. [드라이브 배포 일정과 공유 기능](https://workspaceupdates.googleblog.com/2026/12/preview-html-files-natively-in-google-drive.html)

산점도 후보는 두 도구 사이에서 측정 그래프를 교환하는 독자에게, Aurora 후보는 데이터베이스 변경을 배포하는 팀에 맞는다. HTML 후보를 고른 이유는 행사 운영자가 평소 쓰는 공유 폴더에서 문제를 재현하고, 동료 한 사람의 화면과 원자료만으로 수정 결과까지 판정할 수 있기 때문이다. 관심도는 공개된 가이드·영상·실습 기록으로 비교했다.

## 기존 책과의 중복 확인

위키독스의 hae02y 저자 서가와 GitHub의 같은 저자 공개 저장소를 조회하고, 가까운 두 권의 제목과 내용을 대조했다. 《덕DB로 읽는 월말 매출》은 주문 CSV의 결제액을 집계하고 검산하는 책이다. 《스캔한 소식지를 검색 가능한 EPUB으로》는 스캔 지면을 전자책으로 변환해 검색과 읽기 순서를 점검한다. 이번 책은 **이미 집계한 자료를 HTML 한 파일로 전달하고 수신자가 드라이브에서 검토하는 과정**을 다룬다. 확인한 저자 도서와 공개 저장소에서 같은 제목이나 실습을 찾지 못했다. [위키독스 저자 서가](https://wikidocs.net/profile/info/book/39209) · [GitHub 공개 저장소 목록](https://github.com/hae02y?tab=repositories) · [덕DB 위키독스](https://wikidocs.net/book/22399) · [덕DB GitHub 원고](https://github.com/hae02y/duckdb-month-end-sales#readme) · [EPUB 위키독스](https://wikidocs.net/book/22514) · [EPUB GitHub 원고](https://github.com/hae02y/scanned-newsletter-to-searchable-epub#readme)

다른 저자의 위키독스 책 《나홀로 사장님을 위한 AI 활용 with 구글(Google) 생태계》는 개인 구글 계정으로 여러 AI 도구를 업무에 적용하는 안내서다. 이번 기획의 완성물은 행사 결과 보고서 한 파일이며, 작성 도구와 관계없이 받은 사람이 표와 그림을 온전히 읽을 수 있는지를 다룬다. [인접 도서 소개와 목차](https://wikidocs.net/book/21652)
