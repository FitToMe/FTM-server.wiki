## 본인의 로컬환경에 맞게 포트번호 설정하기

`src/main/resources/application.properties` 파일을 보면 다음과 같은 줄이 존재한다.

```
spring.datasource.url=jdbc:mariadb://${MYSQL_HOST:localhost}:3306/db_ftm
```

여기서 `3306`을 해당 컴퓨터에서 `mariadb`가 사용 중인 포트 번호로 변경한다.

> 만약 `mariadb`가 컴퓨터에 설치되어있지 않다면 설치 후 진행한다.

<br>

## database, user 생성

`mariadb`에 `root` 계정으로 로그인 후, 다음 명령어를 실행하면 된다.

```bash
create database db_ftm;
create user 'ftm_user'@'%' identified by '1234';
grant all on db_ftm.* to 'ftm_user'@'%';
```