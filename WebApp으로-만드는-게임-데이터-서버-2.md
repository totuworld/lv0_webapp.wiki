## 알아두기

* [지난 튜토리얼](https://github.com/totuworld/lv0_webapp/wiki/WebApp으로-만드는-게임-데이터-서버-1)에서 WebApp으로 사용자 정보를 기록하고 조회하는 기능을 제작했다. 지난 튜토리얼을 진행하지 않았다면 반드시 먼저 진행한 후 따라하기 바란다.

* 내용상 `$`문자로 시작하는 내용은 $문자를 제외하고 터미널에 입력한다.

---

## 살펴보기

> 저의 게임에 실시간 랭킹을 구현하고 싶습니다.

실시간으로 랭킹을 표현해주는 것을 굳이 내 서버에서 작동할 필요는 없다.

구글이나 애플의 리더보드를 사용하면 되기때문이다.

하지만 게임을 제작하다보면 자신만의 랭킹 서비스를 두고 모두를 통합한 형태로 정보를 제공하고 싶을 수 있다.


관계형 데이터베이스(RDB)로 어떻게 처리하는지 알아보고 Azure의 Redis Cache를 사용하여 변경하는 과정을 알아보자.

지난 튜토리얼에서 Redis Cache가 새로 추가된 구조라고 생각하면 된다.

![lv0_webpp 구조 업데이트 ](https://github.com/totuworld/lv0_webapp/blob/master/doc/imeges/webapp_e_08.png)

---

## 점수 기록

### Score 모델 추가

먼저 점수를 기록할 Score 테이블을 추가하자.

id | score
--- | ---
1 | 100

표는 id와 score를 컬럼으로 가지는 Score 테이블이다. id 컬럼은 User 테이블의 id를 사용할 것이다.


웹 어플리케이션에 추가하도록 하자.


1. models/score.js 작성
   modles 폴더에 score.js 파일을 작성하고 [소스코드](https://gist.githubusercontent.com/totuworld/3e8aefcf6e0becc39f3a/raw/84370a131859c3705e9edb20796f66cca1f28207/model_score.js) 내용을 넣는다.


---

### Score 라우터 추가

라우터는 전화 교환국으로 이해하면 된다. 어떤 정보를 찾고자 요청하면 어디에 데이터가 있는지 연결해주는 것이다.

점수 기록 기능을 가진 score.js 파일을 추가하도록 하자.

1. routes/score.js 작성
   routes폴더에 score.js 파일을 추가하고 [소스코드](https://gist.githubusercontent.com/totuworld/3e8aefcf6e0becc39f3a/raw/f4d73b36b50f2f153378b46dc4caf08b518d7afc/route_score.js)내용을 넣는다.

2. app.js 파일 수정
   root에 위치한 app.js 파일에 `var users = require('./routes/users');` 부분을 찾아서 아래에 다음 내용을 추가한다.
   ```javascript
   var score = require('./routes/score');
   ```
   
   그리고 `app.use('/users', users);` 부분 아래에 다음 내용을 추가한다.
   ```javascript
   app.use('/score', score);
   ```

이제 웹 어플리케이션에 `/score`로 들어오는 요청은 score.js 파일로 연결되게 된다.

앞의 내용에서 app.js 파일을 수정하지 않은 것은 users.js이 기본 제공이라 이미 추가되어있었기 때문이다.


score.js에서 점수를 기록하는 것은 아래 순서도와 같은 흐름을 가진다.

![add score 순서도](https://github.com/totuworld/lv0_webapp/blob/master/doc/imeges/webapp_e_05.png)

---

## 실시간 랭크 확인

### 캐시를 왜 사용하는가?

RDB를 활용하여 상위 랭커 10명의 정보를 획득하는 방법은 아래와 같다.

1. Score 테이블, 점수 기준으로 정렬 후 10명의 정보요청하는 SQL 쿼리 요청.

2. User 테이블에서 이름을 로딩하여 각 데이터와 매칭한다.

이때 발생하는 문제는 `테이블의 Row가 증가할 수 록 성능 저하`되는 것이다.

그래서 `일정 시간 단위로 계산하여 저장해두고 해당 값을 읽어서 사용`하는 대안을 사용하곤 한다.


하지만 캐시를 사용하면 이러한 정보를 손쉽게 정렬하여 가져올 수 있어서 지연이 발생하는 대안이나 성능 저하가 심한 방법을 사용하지 않아도 된다.


### Azure Redis Cache 준비 

1. [Azure 포털](http://portal.azure.com)에서 Redis Cache를 준비한다.

   [Azure Redis Cache를 Node.js와 함께 사용하는 방법](https://azure.microsoft.com/ko-kr/documentation/articles/cache-nodejs-get-started/)에서 `Azure에 Redis 캐시 만들기`부터 `비 SSL 끝점 사용`부분까지 살펴보고 따라하면 된다.

2. redis 모듈 설치

   터미널에서 아래 명령을 실행한다.
   ```bash
   $ npm install redis bluebird --save 
   ```
   
   redis는 Azure Redis Cache를 사용하기 위해 설치한 것이고 bludbird는 이를 ECMAScript2015(ES2015)에 제안된 기능 중 [Promise](https://babeljs.io/docs/learn-es2015/#promises)를 사용하여 redis를 사용하기 위해서 설치한 것이다.


### 점수 기록방법 변경

점수를 기록할 때 Score 테이블에 기록한 후 Redis Cache에도 기록하도록 점수 기록 방법을 변경해보자.

1. utils/redisCtrl.js 추가
   root에 `utils` 폴더를 생성하고 `redisCtrl.js` 파일을 추가하여 [소스코드](https://gist.githubusercontent.com/totuworld/3e8aefcf6e0becc39f3a/raw/fba4f68151b49e342cbea862ff667222e52caeca/redisCtrl.js)를 반영한다.

   redisCtrl.js에 Redis Cache와 데이터를 주고 받을 때 필요한 메서드를 몇가지 만들어두었다.

2. redisCtrl.js 파일 수정
   9번째 줄을 보면 아래와 같은 내용이 있다.
   ```javascript
   var client = redis.createClient(6379,'{name}.redis.cache.windows.net', {auth_pass: '{primary key}' });
   ```
   {name}과 {primary key}부분을 수정해야한다. 해당 내용은 [Azure Redis Cache를 Node.js와 함께 사용하는 방법](https://azure.microsoft.com/ko-kr/documentation/articles/cache-nodejs-get-started/)을 진행할 때 `DNS Name`과 `기본 키`로 대체하면 된다.

3. routes/score.js 변경
   routes폴더의 score.js 내용을 수정해야한다.
   먼저 `var models = require('../models');` 아래에 다음 내용을 추가한다.
   ```javascript
   var redisCtrl = require('../utils/redisCtrl');
   ```

   그리고 나서 아래와 같은 부분을 찾는다.
   ```javascript
   .then(function(){
	//결과 전송
	res.send({result:0, score:totalScore});
   });
   ```
   
   위 부분을 다음과 같이 수정한다.
   ```javascript
    .then(function(){
	//Redis에 점수 기록
	return redisCtrl.UpdateScore(req.params.id, totalScore);
   })
   .then(function(){
	//결과 전송
	res.send({result:0, score:totalScore});
   });
   ```

   결과를 전송하기 전에 Redis Cache에도 결과를 기록하도록 한 것이다.

이제 score.js에서 점수를 기록하는 것이 아래 순서도처럼 변경된 것이다.

![add score 순서도 변경](https://github.com/totuworld/lv0_webapp/blob/master/doc/imeges/webapp_e_06.png)

---

## 실시간 랭크 확인

Redis Cache에 점수를 기록하게 되었으니 실시간 랭크를 확인해보도록 하자.

### 실시간 랭크 기능 추가

1. routes/score.js 기능 추가

   routes폴더의 score.js 파일에 [소스코드](https://gist.githubusercontent.com/totuworld/3e8aefcf6e0becc39f3a/raw/5fdedd69bf8d295ad2fe0c7ad681181f0a0cf94b/rank_score.js) 내용을 `module.exports = router;` 위쪽에 붙여넣는다.

실시간으로 랭크를 확인하는 기능으로 다음 순서도처럼 작동한다.

![상위랭커 순서도](https://github.com/totuworld/lv0_webapp/blob/master/doc/imeges/webapp_e_07.png)


## Unity 연결

### Azure WebApp 배포

1. 터미널에서 웹 어플리케이션 폴더로 이동
2. Azure WebApp에 반영할 내용 작성
   ```bash
   $ git add *
   $ git commit -m "여러분이 입력하고 싶은 내용"
   ```

3. master 브랜치에 배포진행
   ```bash
   $ git push azure master
   ```

### Unity에서 사용하기

1. [사용한 Unity 소스코드](https://github.com/totuworld/lv0_webapp_unity_client/archive/0.0.1.zip)를 다운받아서 실행한다.
> Unity 5.x 버전 사용

2. `Hat Trick - The Catch Game - _Scenes`폴더의 Hat Trick 씬을 연다.

3. Hierarchy에서 `GameController` 게임오브젝트를 선택하여 `HT_GameController`의 `Host`를 WebApp URL로 변경한다.

4. HT_GameController.cs 파일을 편집한다.
   `Hat Trick - The Catch Game/Scripts` 폴더 아래에 `HT_GameController.cs`파일을 에디터로 열어보자.
   148번째 줄에 `void SendScoreProcess()` 메서드가 있을 것이다.

   해당 내용을 아래와 같이 변경한다.
   ```csharp
   void SendScoreProcess()
   {
	//점수 보낸다.
	//TODO : Score send 기능 제작 후 작동 가능.
	SendScoreToServer(()=>{
		//TODO : ranker 로딩 기능 제작 후 작동 가능.
		GetTopRanker(ViewRankAndRestartButton);
		//ViewRankAndRestartButton();
	});
   }
   ```
   `ViewRankAndRestartButton();` 부분을 주석처리하고 `GetTopRanker(ViewRankAndRestartButton);`부분의 주석을 해제한 것이다.

게임을 실행하여 점수가 기록되는 것과 상위 랭커의 점수를 보는 것을 확인할 수 있다.

---

[완료된 웹 어플리케이션 소스코드](https://github.com/totuworld/lv0_webapp/archive/0.0.2.zip)

[사용한 Unity 소스코드](https://github.com/totuworld/lv0_webapp_unity_client/archive/0.0.1.zip)