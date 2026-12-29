<p><a href="./README.md">← 문승현 프로필</a>　 /　 <a href="./portfolio.pdf">포트폴리오 PDF</a></p>
<h1>사람과 얼굴 탐지 · 영상 속 객체 탐지</h1>
<p align="center"><b>대학교 졸업작품</b>　 /　 졸업작품 · 컴퓨터 비전</p>
<p align="center"><a href="./stack.md#cplusplus"><img src="./tech-cplusplus.svg" alt="C++" height="32"></a> <a href="./stack.md#opencv"><img src="./tech-opencv.svg" alt="OpenCV" height="32"></a></p>
<p align="center"><a href="./demo.md#vision"><img src="./go-demo.svg" alt="시연 보기" height="35"></a> <a href="./portfolio.pdf"><img src="./go-pdf.svg" alt="포트폴리오 PDF" height="35"></a> <a href="./notes.md#vision"><img src="./go-notes.svg" alt="개발 노트" height="35"></a></p>
<a href="./demo.md#vision"><img src="./vision.svg" alt="영상 속 객체 탐지 시안" width="100%"></a>
<p align="center"><sub>가상 화면 · 이미지를 누르면 시연 페이지로 이동합니다.</sub></p>
<h2>프로젝트 소개</h2>
<p>영상에서 사람을 세고 얼굴의 위치를 표시합니다.</p>
<p><b>담당</b>　영상 처리 · 사람과 얼굴 탐지</p>
<h2>기능 흐름</h2>
<ol><li>영상 프레임 입력</li><li>사람 영역 표시</li><li>얼굴 위치 확인</li></ol>
<h2>사람 수와 얼굴 수를 왜 따로 셀까?</h2>
<p>같은 장면에서 탐지 대상을 사람에서 얼굴로 바꿉니다. 대상에 맞게 경계 상자와 집계 기준을 바꿉니다.</p>
<p>등을 보이거나 얼굴이 가려진 사람도 영상에 들어옵니다. 두 숫자를 독립적으로 표시해야 이런 차이를 설명할 수 있습니다.</p>
<p>화면의 숫자는 예시 장면의 탐지 개수입니다. 영상 전체의 순인원이나 모델 정확도를 뜻하지 않습니다.</p>
<a href="./notes.md#vision">판단 기준과 테스트 예시 보기 →</a>
<hr>
<p align="center"><a href="./README.md">전체 프로젝트</a>　　 <a href="./shiftmate.md">ShiftMate →</a></p>
