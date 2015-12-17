## 살펴보기

> 저의 게임에 실시간 랭킹을 구현하고 싶습니다.

실시간으로 랭킹을 표현해주는 것을 굳이 내 서버에서 작동할 필요는 없다.

구글이나 애플의 리더보드를 사용하면 되기때문이다.

하지만 게임을 제작하다보면 자신만의 랭킹 서비스를 두고 모두를 통합한 형태로 정보를 제공하고 싶을 수 있다.


관계형 데이터베이스(RDB)로 어떻게 처리하는지 알아보고 캐시 중 Redis를 사용하여 변경하는 과정을 알아보자.

---

## 점수 기록

### Score 모델 추가

먼저 점수를 기록할 Score 테이블을 추가하자.

id | score
-- | ---
1 | 100

표는 id와 score를 컬럼으로 가지는 Score 테이블이다. id 컬럼은 User 테이블의 id를 사용할 것이다.


웹 어플리케이션에 추가하도록 하자.


1. models/score.js 작성
   modles 폴더에 score.js 파일을 작성하고 [소스코드](https://gist.githubusercontent.com/totuworld/3e8aefcf6e0becc39f3a/raw/84370a131859c3705e9edb20796f66cca1f28207/model_score.js) 내용을 넣는다.


---

### Score 라우터 추가

