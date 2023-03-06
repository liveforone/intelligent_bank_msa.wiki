## Feign Client 활용 전략
* feign client는 간단한 데이터를 조회하는데에 쓰인다.
* 만약 데이터의 규모가 거대해지고, 일례로 1년간 거래내역을 뽑아서 통계를 내는 등의 조회를 할때에는
* read-only DB를 사용한다. 
* 이런 일이 아니라 계좌 정보를 조회하거나, 회원정보를 조회하거나 하는 간단한 조회작업은 feign client를 통해서 타 서비스에 조회 요청을 보낸다.

## Feign Client의 주의점
* 현재 feign의 주의점은 요청하는 http method와 같은 메소드를 가지고 있어야한다는 것이다.
* rest-api라는 상태를 전달하는 transfer 역할이라고 보면 간단하다.
* 따라서 모든 상태가 전송되고 전이된다.
* post 요청 -> feign get사용 이 불가하는 것이다.
* post 요청 -> feign post 사용 해야하만 가능하다.
* 하나의 http request안에서 feign을 호출하게되면 같은 http method로 전이가 된다. 
* 따라서 method가 다르다면 feign이 호출되지 않는다.
* 이 부분을 놓치면 많은 에러를 경험하게 되니 주의하자.

## Feign client의 주의점이 적용되는 곳
* 바로 circuit breaker의 fallback controller가 그러하다.
* post로 입력받은 api에 대해 fallback 해주고 싶다면 post로 fallback response 해야한다.
* rest-api를 사용하는 모든 곳에서는 http method에 주의하고, 상태가 전이된다는 점을 염두하자.