## Architecture
- Spring Boot
- JPA
- Gradle
- AWS Aurora

***

## 고민
### 1. TODO list -> DB에 저장하는 방식
사용자의 행위를 DB에 저장하는 방식을 아래와 같이 생각해볼 수 있었다.
1. 사용자의 CRUD 과정을 전부 back단의 API로 호출하여 DB에 업데이트
> - 사용자가 task를 insert/update 할때마다 별도로 저장 버튼을 눌러야 하는 것은 너무 번거롭게 느껴진다. <br>
2. 사용자의 CRUD 과정은 일단 localStorage에 기록. backend에서 localStorage를 일정 주기로 읽어가 변경사항 DB에 update.
> - 변경되지 않은 사항과 변경된 사항을 어떻게 구분하여, update를 시킬 것인지에 대한 고민이 필요.

일단 버전1 과정에서는 1번의 방식으로 구현해보기로 한다.

### 2. List Paging


