> 디테일 페이지는 댓글&대댓글&좋아요&북마크&공감&비공감 CRUD 기능을 제공합니다. 


|영화 상세 정보|추천 영화|
|--|--|
|<img width=1000 src="https://github.com/Yang-ah/select_movie/assets/97151214/91489a7b-4c03-4013-bd3d-a4b2294f4f3d" />|<img width="200" src="https://github.com/Yang-ah/select_movie/assets/97151214/fa80187d-6822-461e-9892-d7430294aa21"/>|
|디테일 페이지 접속 시, 영화 상세 정보&북마크&좋아요 조회 API 호출하여 UI 랜더링|API response array에<br>동일 영화가 있다면 제외하고 UI 랜더링|
<br>
<br>

|리뷰 생성|로그아웃 상태 시, 권한 제한|
|--|--|
|<img width=600 src="https://github.com/Yang-ah/select_movie/assets/97151214/1532a96a-3b9f-46b0-9b71-9df98f2690c1" />|<img width=600  src="https://github.com/Yang-ah/select_movie/assets/97151214/76d08768-faf9-4679-82fb-7f04101b7a24" />|
|∙ 별 SVG를 transform reflect를 통해 0.5점 단위 평점 만들었음 <br> ∙ mouseEnter, mouseLeave 이벤트를 통해 색상 변경 <br> ∙ click event로 원하는 위치 클릭 시 색상 변경 <br> ∙ 공감&비공감 : 공감/비공감 누적 수, 클릭 여부 출력 <br> ∙ 공감/비공감 여부에 따라서 엄지 버튼 클릭 시 생성/삭제 api 호출 후 랜더링|recoil을 통해 로그인 상태를 전역적으로 관리하여, 로그아웃 상태일 땐 좋아요/북마크/리뷰 작성 불가|



