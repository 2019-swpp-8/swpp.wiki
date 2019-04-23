# Design and Planning Document
## System Architecture
### MVC
![](https://github.com/2019-swpp-8/swpp/blob/master/wiki/MVC.png)

이 프로젝트는 위 그림에서 나타난 것과 같이 7개 view와 6개 model로 구성되어 있다.

### View
 
Requirements and Specification 문서에서 구성했던 user interface는 다음과 같다. 다만, 매칭 알고리즘이 튜티->튜터의 1개 방향으로 국한됨에 따라 튜티 객체에 관련된 내용은 삭제되어야 하고, Sprint 2 중으로 spec이 좀 더 명확해졌을 때 수정하여 다시 그림을 제작할 계획이다.

각 페이지의 기능과 요구사항은 아래와 같다.
1.	Sign up page (‘/sign_up’)
-	새로운 사용자의 가입이 이루어진다
-	Username과 password(2회), e-mail을 입력으로 받는다
-	여력이 된다면 CAPTCHA API를 도입하여 자동가입을 방지한다

2.	Main page (‘/’)
-	로그인이 이루어진다
-	About us, 최근 등록된 튜터 등의 내용을 표시한다
-	프로파일 버튼을 누르면 Profile page로 이동한다
-	튜터 검색 버튼을 누르면 Search page로 이동한다
-	알림 버튼을 누르면 Inbox page로 이동한다

3.	Profile page (‘/profile’)
-	사용자의 정보(전공, 관심분야, 연락처, 튜터정보)를 표시한다
-	수정 버튼을 누르면 사용자의 정보 변경사항을 입력으로 받는다
-	사용자가 참여하는 튜터링을 표시한다
-	특정 튜터링을 클릭하면 해당하는 Request Detail page로 이동한다

4.	Search page (‘/search’)
-	과목, 시간대, 관심 분야 필터를 입력으로 받는다
-	검색 버튼을 누르면 해당 필터에 부합하는 튜터 목록을 표시한다
-	튜터를 클릭하면 해당 튜터에 대한 Request Post page로 이동한다

5.	Request Post page (‘/request/create’)
-	Search page에서 넘어올 때 튜터, 과목, 관심 분야를 받아와 해당 항목을 자동 완성한다
-	상세 내용, 보수 항목을 입력으로 받는다
-	신청 버튼을 누르면 해당 튜터에게 알림이 생성되고 Main page로 이동한다
-	취소 버튼을 누르면 Search page로 이동한다

6.	Request Detail page (‘/request/:id’)
-	해당 튜터링에 대한 정보(튜터, 과목, 상세 정보, 보수)를 표시한다
-	[튜터] 거절 버튼을 누르면 튜티에게 알림이 생성되며 요청이 삭제된다
-	[튜터] 수락 버튼을 누르면 튜티에게 알림이 생성된다
-	튜터가 튜터링 요청을 수락한 경우 서로의 연락처가 표시된다
-	[튜티] 수정 버튼을 누르고 정보를 수정할 경우 해당 튜터에게 알림이 생성된다
-	[튜티] 완료 버튼을 누를 경우 튜터링이 완료된다.
-	중단 버튼을 누를 경우 튜터링이 중단되고 상대방에게 알림이 생성된다

7.	Inbox page (‘/inbox’)
-	사용자에게 알림을 표시한다
-	삭제 버튼을 누르면 해당 알림을 삭제한다
-	알림을 클릭하면 해당하는 Request Detail page로 이동한다

### Controller 
![](https://github.com/2019-swpp-8/swpp/blob/master/wiki/Controller.png)

## Design Details
### Algorithm for Tutoring Request model
튜터링은 특정 과목에 대해 튜터와 튜티 모두 가능한 시간대에 이루어져야 하고, 튜티의 세부 요구 사항(기간, 방식 등)과 제시한 보수에 대해 튜터의 동의가 이루어져야 한다. 따라서, 튜티가 과목과 시간대를 필터로 가능한 튜터의 목록을 확인하고, 그 중 마음에 드는 사람에게 세부 요구사항과 보수를 포함한 요청을 보내 튜터가 수락하면 매칭하는 방식으로 구현할 것이다.

시간대 매칭은 생각보다 복잡한 일인데, 먼저 시간대를 어떤 자료구조로 저장할 지 결정해야 한다. 튜터가 가능한 시간대를 일주일의 7개 요일에 대해 각각 하루를 30분 단위 48개 구간으로 쪼개서 가능한 여부를 64bit-int의 각 비트에 저장하고, 튜티가 원하는 시간대 역시 같은 방식으로 저장하면 둘을 bitwise-AND 연산한 결과가 공통으로 가능한 시간대가 된다. 이 때, 검색 설정에 총 시간(예: 총 3시간 이상)과 최소 단위시간(예: 튜터링 한 번에 최소 1시간)을 정할 수 있도록 하여 비현실적인 검색 결과가 나타나지 않도록 구현할 것이다.

### RESTful API
![](https://github.com/2019-swpp-8/swpp/blob/master/wiki/REST.png) 

## Implementation Plan
구현해야 할 페이지는 크게 ‘Sign Up’, ‘Main’, ‘Profile’, ‘Search’, ‘Request Post’, ‘Request Detail’, ‘Inbox’가 있고, 이들 간에는 종속성이 있기에 개발 순서를 신중히 고려해야 한다. ‘Sign up’과 ‘Main’ 페이지 프론트엔드 구현 및 백엔드 API 구현의 마무리를 sprint 2에 하고, ‘Search’ 페이지의 구현을 sprint 3에 한 후, ‘Request Post’와 ‘Request Detail’ 페이지의 구현을 sprint 4에, ‘Inbox’와 (있다면) 추가로 필요한 페이지를 sprint 5에 구현할 계획이다.

## Testing Plan




