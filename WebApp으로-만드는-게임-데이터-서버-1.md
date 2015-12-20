## 알아두기

내용상 `$`문자로 시작하는 내용은 $문자를 제외하고 터미널에 입력한다.

---

## 살펴보기

인디 게임을 만들다보면 다음과 같은 요구 사항이 발생된다.

> 게임을 개발하고 출시하고 보니, 해외에서 크랙 유저들이 너무 많아서, 데이터의 값을 보호하는 방법을 구상하다가 서버로 데이터 처리를 하고 싶습니다.

이때 웹 상에 저장소를 만들고 저장한다면 편리하다.

이 튜토리얼에서는 Azure WebApp을 생성한 후 express 웹 프레임 워크를 통해서 웹 어플리케이션을 제작한다.

그리고 Azure SQL Database를 생성하고 웹 어플리케이션에 sequelize란 ORM을 통해서 연결한다.

ORM을 활용하여 테이블을 정의하는 것과 해당 테이블에 새로운 데이터를 입력(INSERT)하거나 조회(SELECT)하는 방법도 알아볼 것이다.

전체 구조는 아래와 같다.

![lv0_webpp 구조](https://github.com/totuworld/lv0_webapp/blob/master/doc/imeges/webapp_e_00.png)

---

## WebApp 준비
### 프로그램 설치

여기서는 Node.js를 활용하여 웹 어플리케이션을 생성할 것이다. 그리고 Git을 통해서 Azure WebApp에 배포를 할 것이다.

그러므로 OS 환경에 맞게 선택하여 필수 설치 프로그램을 설치한다.

- 필수 설치
	- [Node.js 4.x](https://nodejs.org/en/)
	- [Git](http://git-scm.com/)
- 선택 설치
	- [Visual Studio Code](https://code.visualstudio.com/)
	- 기타 Text 에디터

---

### Azure WebApp 생성

[Azure 포털](https://portal.azure.com/)에서 WebApp을 생성한다.

[Azure 앱 서비스에서 Node.js 웹 앱 만들기](https://azure.microsoft.com/ko-kr/documentation/articles/web-sites-nodejs-develop-deploy-mac/#git) 문서의 `웹 앱 만들기 및 Git 게시 설정` 부분을 참고


---

### 웹 어플리케이션 생성하기

Node.js에서 활용할 수 있는 웹 프레임워크는 다양하지만 예제가 많은 `express.js`를 활용하도록 하겠다.

`express.js` 프레임워크를 사용해서 웹 어플리케이션을 생성해보자.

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

   웹 어플리케이션의 기본적인 구조가 생성되었다.


3. *server.js* 작성

   Azure WebApp은 root폴더에 위치한 `server.js`파일을 통해서 실행된다. 

   * bin/www 파일을 복사 한후 root 폴더에 *server.js* 파일을 생성하고 내용을 붙여 넣는다.

   * server.js 파일의 7번째 줄을 아래와 같이 수정한다. 
      ```javascript
      var app = require('./app');
      ```

4. package.json 수정

   package.json은 웹 어플리케이션에 필요한 정보를 담는다. 몇가지 부분을 수정해보자.

   `scripts`의 `start`를 `node server.js`로 변경한다.
   `engines`를 추가하고 `"node":"4.x.x"`로 설정한다.

   자세한 내용은 아래를 참고한다.

   ```json
  "scripts": {
    "start": "node server.js"
  },
  "engines":{"node":"4.x.x"},
   ```
   
   engines를 설정한 이유는 Azure WebApp이 Node.js를 작동시킬 때 사용하는 버전이 달라서 생기는 오류를 막고자 버전명을 명시한 것이다.
   scripts의 start는 웹 어플리케이션이 어떤 파일을 통해서 실행되는지 명시한다.

---

## 데이터 모델

### 관계형 모델

관계형 모델이란
> 테이블 , 컬럼 들과 같은 DB객체에 관계를 정의해 DB의 무결성과 성능을 높이자

엑셀의 시트처럼 데이터를 기록한다고 생각하면 된다.

![관계형 모델](https://github.com/totuworld/lv0_webapp/blob/master/doc/imeges/wepapp_e_03.png)


### SQL Database 준비

이제 사용할 관계형데이터베이스를 준비해야한다.

여기서는 [Azure 포털](https://portal.azure.com/)에서 SQL Database 생성한다.

[SQL 데이터베이스 자습서: 샘플 데이터 및 Azure 포털을 사용하여 빠르게 SQL 데이터베이스 만들기](https://azure.microsoft.com/ko-kr/documentation/articles/sql-database-get-started/)내용을 참고

---

### 모델 준비 1

> [Object-Relational Mapping이란?](http://wiki.javajigi.net/pages/viewpage.action?pageId=3081#Object-RelationalMappingStrategies-ObjectRelationalMapping%EC%9D%B4%EB%9E%80%3F) 중 일부 발췌
>> 객체와 테이블, 시스템(RDBMSs)을 변형 및 연결해주는 작업

ORM을 사용하면 SQL문법을 몰라도 손쉽게 관계형 데이터베이스를 조작할 수 있어서 사용한다.

1. ORM 설치

   ```
   $ npm install sequelize tedious --save
   ```
   
   sequelize는 ORM이고 tedious는 SQL Database를 조작할 때 sequelize에서 필요하여 설치한 것이다.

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

   production은 Azure WebApp이 실행될 때 함께 전달되는 환경변수이다. config.json 파일에서 설정에 접할 때 이 환경변수를 통해서 development가 아닌 production에서 값을 읽어서 입력하게 된다.

---

### 모델 준비 2

모델을 모아두는 폴더를 생성하고 이를 등록하는 작업을 진행할 index.js를 생성해보자.

1. **index.js** 작성
   root 경로에 `models`폴더를 생성하고 `index.js`파일을 만든다.

   [소스코드](https://raw.githubusercontent.com/sequelize/express-example/master/models/index.js) 내용을 index.js에 반영한다.

2. server.js 파일 수정

   웹 어플리케이션이 시작 될 때 사용되는 server.js 파일에 ORM을 초기화하는 구문을 추구하는 과정이다. 이렇게 처리하면 웹 어플리케이션이 실행되는 동안에 다시 초기화를 진행하는 낭비를 막을 수 있다.
   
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

### 모델 정의

SQL 데이터베이스에 사용할 모델을 정의하도록 한다.

sequelize를 사용하여 모델을 정의할 때는 아래와 같은 구조로 한다.

```
sequelize.define('name', {attributes}, {options})
```

User 테이블을 직접 정의해보자.


1. **models/User.js** 파일 작성

   models 폴더에 User.js 파일을 생성한다.

   [소스코드](https://gist.githubusercontent.com/totuworld/3e8aefcf6e0becc39f3a/raw/5a63c5831e7e293cd7c4680e4912704e53e392c2/user.js) 내용을 User.js 파일에 반영한다.

2. User 테이블

   SQL Database에 생성될 User 테이블은 아래 표와 같은 형태이다.

   id | username | gold | gem
   --- | --- | --- | ---
   1 | test | 99 | 1000

---

### 사용자 기능 추가

User 테이블을 조작할 수 있게 되었으니 아래와 같은 2가지 기능을 제작해보자.

* 사용자 정보 얻기
   GET /users/info/:id

* 사용자 추가
   POST /users/add/:username

둘 중 사용자를 추가하는 동작은 다음 순서도에 따라서 동작한다.

![user add 순서도](https://github.com/totuworld/lv0_webapp/blob/master/doc/imeges/webapp_e_04.png)


routes폴더의 users.js 파일에 해당 기능을 추가해보자.

* **routes/users.js** 파일 편집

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

4. 이 문서의 `Azure WebApp 생성` 부분에서 git 배포 설정을 안했다면 아래 내용 실행, 했다면 5번 명령 진행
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