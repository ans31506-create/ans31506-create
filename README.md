<img src="./moon.svg" width="100%" alt="문승현 · Seunghyeon Moon · Backend Developer">

<p align="center"><b>Java와 Spring Boot로 웹 서비스를 만드는 문승현입니다.</b><br>대여 한 건에 후기 한 개, 자정을 넘긴 근무의 실제 시간처럼<br>서비스에서 지켜야 할 규칙을 코드로 옮깁니다.</p>

<h2>Projects</h2>
<table>
<tr>
<td width="50%" valign="top">
<a href="./shiftmate.md"><img src="./shiftmate.svg" width="100%" alt="ShiftMate · 매장 근무 관리"></a>
<p><b>ShiftMate</b> · 팀 개발 중<br>출퇴근 기록과 업무 인수인계를 맡고 있습니다.</p>
<p><sub>Spring Boot · Flutter</sub><br><a href="./shiftmate.md"><b>근태 설계 보기 →</b></a></p>
</td>
<td width="50%" valign="top">
<a href="./rental.md"><img src="./rental.svg" width="100%" alt="동네 빌림 · 이웃 간 물품 대여"></a>
<p><b>동네 빌림</b> · 팀 프로젝트<br>반납 후 후기 작성과 대여료 결제를 구현했습니다.</p>
<p><sub>Java · JPA · Thymeleaf</sub><br><a href="./rental.md"><b>후기와 결제 보기 →</b></a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="./service.md"><img src="./service.svg" width="100%" alt="A/S 접수 관리 · 수리 이력 관리"></a>
<p><b>A/S 접수 관리</b> · 개인 프로젝트<br>수리 상태를 바꿔도 접수 사진이 유지되도록 했습니다.</p>
<p><sub>Django · MySQL</sub><br><a href="./service.md"><b>처리 과정 보기 →</b></a></p>
</td>
<td width="50%" valign="top">
<a href="./vision.md"><img src="./vision.svg" width="100%" alt="객체 탐지 · 영상 속 사람과 얼굴"></a>
<p><b>객체 탐지</b> · 졸업작품<br>영상에서 사람 수를 집계하고 얼굴과 눈을 탐지했습니다.</p>
<p><sub>C++ · OpenCV · YOLO</sub><br><a href="./vision.md"><b>탐지 과정 보기 →</b></a></p>
</td>
</tr>
</table>
<h2>Tech Stack</h2>
<table>
<tr><td><b>Backend</b></td><td><code>Java</code> <code>Spring Boot</code> <code>Spring Data JPA</code> <code>Django</code></td></tr>
<tr><td><b>Web &amp; App</b></td><td><code>Thymeleaf</code> <code>JavaScript</code> <code>Flutter</code></td></tr>
<tr><td><b>Database</b></td><td><code>MySQL</code> <code>H2</code></td></tr>
<tr><td><b>Vision</b></td><td><code>C++</code> <code>OpenCV</code> <code>YOLOv4</code></td></tr>
</table>
<h2>문제 해결 기록</h2>
<details><summary><b>조회 기간을 연달아 바꾸면 어떤 응답을 보여줘야 할까?</b></summary>
<p>후기 화면에서 최근 30일을 누르고 바로 최근 6개월을 누르면 첫 요청이 더 늦게 도착할 수 있습니다. 사용자가 마지막으로 선택한 기간의 응답만 목록에 반영하도록 처리했습니다.</p>
<a href="./rental.md">동네 빌림의 후기 조회 흐름 →</a>
</details>
<details><summary><b>처리 상태만 바꿨는데 접수 사진이 사라진다면?</b></summary>
<p>상태를 변경할 때 파일 입력란이 비어 있어도 저장된 사진을 유지해야 합니다. 새 사진을 첨부한 경우에만 데이터베이스의 파일 경로를 변경했습니다.</p>
<a href="./service.md">A/S 접수 관리의 수정 조건 →</a>
</details>
