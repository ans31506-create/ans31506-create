<p><a href="./README.md">← 프로필</a>　 ·　 <a href="./portfolio.pdf">포트폴리오 PDF</a></p>
<h1>A/S 접수 관리</h1>
<p align="center"><b>수리 이력 관리</b>　 ·　 개인 프로젝트</p>
<p align="center"><a href="./stack.md#python"><img src="./tech-python.svg" alt="Python" height="27"></a> <a href="./stack.md#django"><img src="./tech-django.svg" alt="Django" height="27"></a> <a href="./stack.md#mysql"><img src="./tech-mysql.svg" alt="MySQL" height="27"></a></p>
<p align="center"><a href="./portfolio.pdf"><img src="./go-pdf.svg" alt="포트폴리오 PDF" height="30"></a> <a href="./demo.md#service"><img src="./go-demo.svg" alt="시연 보기" height="30"></a> <a href="./notes.md#service"><img src="./go-notes.svg" alt="개발 노트" height="30"></a></p>
<p align="center"><a href="./demo.md#service"><img src="./service.svg" alt="수리 이력 관리 시안" width="680"></a></p>
<p align="center"><sub>가상 데이터로 만든 시연 화면입니다.</sub></p>
<h2>프로젝트 소개</h2>
<p>제품 사진과 고장 증상을 접수하고 수리 진행 상황을 한눈에 확인하는 서비스입니다.</p>
<p><b>담당</b>　고장 사진 등록과 수리 현황 집계</p>
<h2>기능 흐름</h2>
<ol><li>사진과 증상 등록</li><li>수리 상태 변경</li><li>접수 현황 갱신</li></ol>
<h2>상태만 바꾸면 접수 사진은 어떻게 될까?</h2>
<p>접수 번호 024의 처리 상태를 완료로 바꿉니다. 새 사진을 첨부한 경우에만 기존 파일 경로를 교체합니다.</p>
<p>사진 교체와 상태 변경을 서로 독립된 작업으로 나누면 담당자가 파일을 다시 올릴 필요가 없습니다.</p>
<p>집계할 때 상태값 양끝의 공백을 제거해 같은 상태가 서로 다른 항목으로 분리되는 일을 막습니다.</p>
<a href="./notes.md#service">개발 노트 보기 →</a>
<hr>
<p align="center"><a href="./README.md">전체 프로젝트</a>　　 <a href="./vision.md">사람과 얼굴 탐지 →</a></p>
