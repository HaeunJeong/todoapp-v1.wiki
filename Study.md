### JPA

- Entity 클래스(DB Layer)과 Request/Response DTO를 분리시켜 사용하기
> View layer인 Request/Response DTO는 자주 변경이 필요하기에, 역할을 분리시켜 사용해야 함.<br>
> Controller에서는 View layer의 DTO에 접근하여 사용.