<p><a href="./README.md">← 문승현 프로필</a>　 /　 <a href="./portfolio.pdf">포트폴리오 PDF</a></p>
<h1>개발 노트</h1>
<p align="center"><a href="./notes.md#shiftmate">ShiftMate</a>　·　<a href="./notes.md#rental">동네 빌림</a>　·　<a href="./notes.md#service">A/S 접수 관리</a>　·　<a href="./notes.md#vision">사람과 얼굴 탐지</a></p>
<a name="shiftmate"></a>
<h2 id="shiftmate">ShiftMate</h2>
<h3>자정을 넘긴 근무는 몇 시간일까?</h3>
<table><tr><th>상황</th><td>월요일 22시에 출근해 화요일 02시에 퇴근했습니다.</td></tr><tr><th>해결 기준</th><td>날짜를 포함한 두 시각의 차이에서 휴게시간을 뺍니다.</td></tr><tr><th>예상 결과</th><td>전체 4시간에서 30분을 빼면 실근무는 3시간 30분입니다.</td></tr></table>
<p>퇴근 기록이 없으면 근무를 확정하지 않고 정정 요청으로 이어집니다.</p>
<p align="center"><a href="./demo.md#shiftmate"><img src="./go-test.svg" alt="배포 데모" height="32"></a> <a href="./shiftmate.md"><img src="./go-portfolio.svg" alt="포트폴리오" height="32"></a> <a href="./notes.md#shiftmate"><img src="./go-notes.svg" alt="개발 노트" height="32"></a></p>
<a name="rental"></a>
<h2 id="rental">동네 빌림</h2>
<h3>먼저 누른 버튼의 응답이 나중에 오면?</h3>
<table><tr><th>상황</th><td>최근 30일을 누른 직후 최근 6개월을 선택했습니다.</td></tr><tr><th>해결 기준</th><td>마지막 요청의 결과만 평점과 후기 수에 함께 반영합니다.</td></tr><tr><th>예상 결과</th><td>평점 4.9점과 후기 8건이 4.6점과 42건으로 바뀝니다.</td></tr></table>
<p>대여 승인 후 결제창을 열고 결제 결과를 확인합니다. 이 시안에서는 결제가 발생하지 않습니다.</p>
<p align="center"><a href="./demo.md#rental"><img src="./go-test.svg" alt="배포 데모" height="32"></a> <a href="./rental.md"><img src="./go-portfolio.svg" alt="포트폴리오" height="32"></a> <a href="./notes.md#rental"><img src="./go-notes.svg" alt="개발 노트" height="32"></a></p>
<a name="service"></a>
<h2 id="service">A/S 접수 관리</h2>
<h3>상태만 바꾸면 접수 사진은 어떻게 될까?</h3>
<table><tr><th>상황</th><td>접수 번호 024의 처리 상태를 완료로 바꿉니다.</td></tr><tr><th>해결 기준</th><td>새 사진을 첨부한 경우에만 기존 파일 경로를 교체합니다.</td></tr><tr><th>예상 결과</th><td>사진은 유지되고 처리 중은 7건, 완료는 17건이 됩니다.</td></tr></table>
<p>집계할 때 상태값 양끝의 공백을 제거해 같은 상태가 서로 다른 항목으로 분리되는 일을 막습니다.</p>
<p align="center"><a href="./demo.md#service"><img src="./go-test.svg" alt="배포 데모" height="32"></a> <a href="./service.md"><img src="./go-portfolio.svg" alt="포트폴리오" height="32"></a> <a href="./notes.md#service"><img src="./go-notes.svg" alt="개발 노트" height="32"></a></p>
<a name="vision"></a>
<h2 id="vision">사람과 얼굴 탐지</h2>
<h3>사람 수와 얼굴 수를 왜 따로 셀까?</h3>
<table><tr><th>상황</th><td>같은 장면에서 탐지 대상을 사람에서 얼굴로 바꿉니다.</td></tr><tr><th>해결 기준</th><td>대상에 맞게 경계 상자와 집계 기준을 바꿉니다.</td></tr><tr><th>예상 결과</th><td>두 사람의 전신을 감싼 상자가 얼굴 위치로 옮겨갑니다.</td></tr></table>
<p>화면의 숫자는 예시 장면의 탐지 개수입니다. 영상 전체의 순인원이나 모델 정확도를 뜻하지 않습니다.</p>
<p align="center"><a href="./demo.md#vision"><img src="./go-test.svg" alt="배포 데모" height="32"></a> <a href="./vision.md"><img src="./go-portfolio.svg" alt="포트폴리오" height="32"></a> <a href="./notes.md#vision"><img src="./go-notes.svg" alt="개발 노트" height="32"></a></p>
<hr>
<p align="center"><a href="./README.md">전체 프로젝트</a>　　 <a href="./shiftmate.md">ShiftMate →</a></p>
