db 결정되면
db 테이블에 CRUD 올리는 방식으로 


소셜 로그인은 세션 X DB에 저장

- 주차장과 리뷰<br>
GET  /parks            검색창에 쿼리 받아서<br>
GET  /reviews/{id}   id주차장의 리뷰를 목록으로 뿌린다<br>
POST /reviews/{id}   id주차장의 리뷰를 작성<br>

- 마이페이지<br>
GET  /users/{id}     user name, email, picture 출력<br>