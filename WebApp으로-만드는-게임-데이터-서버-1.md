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

![ho?](doc/imeges/wepapp_e_01.png)


---

## WebApp 준비
### 웹 어플리케이션 생성하기

- 제네레이터(generator) 설치

```bash
$ npm install express-generator -g
```

- `lv0_webapp` 생성

```bash
$ express lv0_webapp
$ cd lv0_webapp
$ npm install
```

- *server.js* 작성

* bin/www 파일을 복사 한후 이름 변경

* 7번째 줄을 아래와 같이 수정

```javascript
var app = require('./app');
```

- package.json 수정
* `scripts`의 `start`를 `node server.js`로 변경
* `engines`를 추가하고 `"node":"4.x.x"`로 설정

```json
  "scripts": {
    "start": "node server.js"
  },
  "engines":{"node":"4.x.x"},
```

---

## 데이터 모델
### SQL Database 준비

Azure 포털에서 SQL Database 생성한다.

---

## 데이터 모델
### 모델 준비 1

- ORM 설치

```
$ npm install sequelize tedious --save
```

- config/config.json 생성

* `{host}`, `{your_username}`, `{your_password}`, `{database}`부분은 Azure SQL Database를 설정할 때 사용한 값으로 대체한다.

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

- **models** 폴더 생성
- **models/index.js** 작성

    [소스코드](https://raw.githubusercontent.com/sequelize/express-example/master/models/index.js)

- server.js 파일 수정

```javascript
var models = require("./models");
//중략
models.sequelize.sync().then(function () {
    console.log('connect sql database');
    server.listen(port);
});
```

---

## 데이터 모델
### 모델 정의

모델 기본 구조

> sequelize.define('name', {attributes}, {options})

<br/>

**modles/User.js** 파일 작성

[소스코드](https://gist.githubusercontent.com/totuworld/3e8aefcf6e0becc39f3a/raw/5a63c5831e7e293cd7c4680e4912704e53e392c2/user.js)

---

## 데이터 모델
### 사용자 기능 추가

- 사용자 정보 얻기
    GET /users/info/:id
- 사용자 추가
    POST /users/add/:username

**routes/users.js** 파일 작성

[소스 코드](https://gist.githubusercontent.com/totuworld/3e8aefcf6e0becc39f3a/raw/19510896ca2d174e510468aa6566f6583d615323/users.js)

---

## Unity 연결

- 가입 이력 확인
    없을 때 /users/add로 가입 시도

---

[완료된 소스코드](https://github.com/totuworld/lv0_webapp/archive/0.0.1.zip)