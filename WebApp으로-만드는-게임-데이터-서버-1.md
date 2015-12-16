## 알아두기

내용상 `$`문자로 시작하는 내용은 $문자를 제외하고 터미널에 입력하면 됩니다.

---

## WebApp 준비
### 프로그램 설치

필수 설치 프로그램은 사용하는 OS 환경에 맞게 선택하여 설치한다.

- 필수 설치
	- [Node.js 4.x](https://nodejs.org/en/)
	- [Git](http://git-scm.com/)
- 선택 설치
	- [Visual Studio Code](https://code.visualstudio.com/)
	- 기타 Text 에디터

---

## WebApp 준비
### Azure WebApp 생성

[Azure 포털](https://portal.azure.com/)에서 WebApp을 생성한다.

[Azure 앱 서비스에서 Node.js 웹 앱 만들기](https://azure.microsoft.com/ko-kr/documentation/articles/web-sites-nodejs-develop-deploy-mac/#git) 문서의 `웹 앱 만들기 및 Git 게시 설정` 부분을 참고


---

## WebApp 준비
### 웹 어플리케이션 생성하기

`express.js` 프레임워크를 사용해서 웹 어플리케이션을 생성한다.

1. 제네레이터(generator) 설치

   ```bash
   $ npm install express-generator -g
   ```

2. `lv0_webapp` 생성

   ```bash
   $ express lv0_webapp
   $ cd lv0_webapp
   $ npm install
   ```

   웹 어플리케이션의 기본적인 구조가 생성되었습니다.


3. *server.js* 작성

   * bin/www 파일을 복사 한후 root 폴더에 *server.js* 파일을 생성하고 내용을 붙여 넣는다.

   * 7번째 줄을 아래와 같이 수정한다. 
      ```javascript
      var app = require('./app');
      ```

4. package.json 수정

   `scripts`의 `start`를 `node server.js`로 변경한다.
   `engines`를 추가하고 `"node":"4.x.x"`로 설정한다.

   자세한 내용은 아래를 참고한다.

   ```json
  "scripts": {
    "start": "node server.js"
  },
  "engines":{"node":"4.x.x"},
   ```

---

## 데이터 모델
### SQL Database 준비

[Azure 포털](https://portal.azure.com/)에서 SQL Database 생성한다.

[SQL 데이터베이스 자습서: 샘플 데이터 및 Azure 포털을 사용하여 빠르게 SQL 데이터베이스 만들기](https://azure.microsoft.com/ko-kr/documentation/articles/sql-database-get-started/)내용을 참고

---

## 데이터 모델
### 모델 준비 1

> [Object-Relational Mapping이란?](http://wiki.javajigi.net/pages/viewpage.action?pageId=3081#Object-RelationalMappingStrategies-ObjectRelationalMapping%EC%9D%B4%EB%9E%80%3F) 중 일부 발췌
>> 객체와 테이블, 시스템(RDBMSs)을 변형 및 연결해주는 작업

ORM을 사용하면 손쉽게 관계형 데이터베이스를 조작할 수 있어서 사용합니다.

1. ORM 설치

   ```
   $ npm install sequelize tedious --save
   ```

2. config/config.json 생성

   `{host}`, `{your_username}`, `{your_password}`, `{database}`부분은 Azure SQL Database를 설정할 때 사용한 값으로 대체한다.

   ```json
   {
       "development": {
           "dialect": "mssql",
           "host":"{host}.database.windows.net",
           "port":1433,
           "username": "{your_username}",
           "password": "{your_password}",
           "dialectOptions":{
               "encrypt": true,
               "database":"{database}"
           }
       },
       "production": {
           "dialect": "mssql",
           "host":"{host}.database.windows.net",
           "port":1433,
           "username": "{your_username}",
           "password": "{your_password}",
           "dialectOptions":{
               "encrypt": true,
               "database":"{database}"
           }
       }
   }
   ```

---

## 데이터 모델
### 모델 준비 2

1. **index.js** 작성
   root 경로에 `models`폴더를 생성하고 `index.js`파일을 만든다.

   [소스코드](https://raw.githubusercontent.com/sequelize/express-example/master/models/index.js) 내용을 index.js에 반영한다.

2. server.js 파일 수정

   * 9번째 줄 `var http = require('http');` 아래에 다음 내용을 추가한다.

   ```javascript
   var models = require("./models");
   ```

   * 아래와 같은 부분을 찾아서 

   ```javascript
   server.listen(port);
   ```

   다음과 같이 수정한다.

   ```javascript
   models.sequelize.sync().then(function () {
       console.log('connect sql database');
       server.listen(port);
   });
   ```

수정이 완료되었으면 웹 어플리케이션이 실행될 때 SQL Database와 연결을 시도하게 된다.

---

## 데이터 모델
### 모델 정의

SQL 데이터베이스에 사용할 모델을 정의하도록 한다.

sequelize를 사용하여 모델을 정의할 때는 아래와 같은 구조로 한다.

```
sequelize.define('name', {attributes}, {options})
```

1. **models/User.js** 파일 작성

   models 폴더에 User.js 파일을 생성한다.

   [소스코드](https://gist.githubusercontent.com/totuworld/3e8aefcf6e0becc39f3a/raw/5a63c5831e7e293cd7c4680e4912704e53e392c2/user.js) 내용을 User.js 파일에 반영한다.

2. User 테이블

   SQL Database에 생성될 User 테이블은 아래 표와 같은 형태이다.

   id | username | gold | gem
   --- | --- | --- | ---
   1 | test | 99 | 1000

---

## 데이터 모델
### 사용자 기능 추가

아래와 같은 2가지 기능을 제작해보자.

1. 사용자 정보 얻기
> GET /users/info/:id

2. 사용자 추가
> POST /users/add/:username



* **routes/users.js** 파일 작성

routes폴더에 users.js 파일을 모두 삭제하고 [소스 코드](https://gist.githubusercontent.com/totuworld/3e8aefcf6e0becc39f3a/raw/19510896ca2d174e510468aa6566f6583d615323/users.js)를 내용에 반영한다.

---

## Unity 연결

### Azure WebApp 배포

1. 웹 어플리케이션 폴더에 아래 [.gitignore](https://github.com/totuworld/lv0_webapp/blob/master/.gitignore) 파일을 생성하여 해당 내용 반영
2. 터미널에서 웹 어플리케이션 폴더로 이동
3. Azure WebApp에 반영할 내용 작성
   ```bash
   $ git add *
   $ git commit -m "여러분이 입력하고 싶은 내용"
   ```

4. [[https://github.com/totuworld/lv0_webapp/wiki/WebApp%EC%9C%BC%EB%A1%9C-%EB%A7%8C%EB%93%9C%EB%8A%94-%EA%B2%8C%EC%9E%84-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%84%9C%EB%B2%84-1#azure-webapp-%EC%83%9D%EC%84%B1 | test]] 부분에서 git 배포 설정을 안했다면 아래 내용 실행, 했다면 5번 명령 진행
   ```bash
   $ git remote add azure {Azure WebApp git 배포 주소}
   ```
   `{Azure WebApp git 배포 주소}`는 아래처럼 Azure 포털에서 확인할 수 있다.
   ![git remote 주소](https://github.com/totuworld/lv0_webapp/blob/master/doc/imeges/wepapp_e_02.png)

5. master 브랜치에 배포진행
   ```bash
   $ git push azure master
   ```


### Unity에서 사용하기

1. [사용한 Unity 소스코드](https://github.com/totuworld/lv0_webapp_unity_client/archive/0.0.1.zip)를 다운받아서 실행한다.
> Unity 5.x 버전 사용

2. `Hat Trick - The Catch Game - _Scenes`폴더의 Hat Trick 씬을 연다.

3. Hierarchy에서 `GameController` 게임오브젝트를 선택하여 `HT_GameController`의 `Host`를 WebApp URL로 변경한다. 

---

[완료된 웹 어플리케이션 소스코드](https://github.com/totuworld/lv0_webapp/archive/0.0.1.zip)

[사용한 Unity 소스코드](https://github.com/totuworld/lv0_webapp_unity_client/archive/0.0.1.zip)