## 1️⃣ 서론

![1](https://github.com/BAEKER-230522/Gateway/assets/115536240/9bb72acf-73c5-4d26-98f8-99f21391dcd1)

안녕하세요 

지금부터 Baeker 를 서비스하면서 겪었던 어려움과 

어떻게 어려움을 해결해왔는지에 대해서 이야기해 보겠습니다.

<br>

프론트 개발자 1명 , 백엔드 개발자 2 명으로 이뤄진

프로젝트 Baeker 는

알고리즘 스터디를 만들고, 스터디 미션을 생성해 팀원과 미션을 완료하고,

포인드를 쌓아 랭킹에 도전하는 웹 어플리 케이션을 서비스하고 있습니다.

<br>

처음부터 프로젝트의 소프트웨어 구조를 MSA 로 시작한 것이 아닌

백엔드 개발자였던 저와 우영님 이렇게 2명으로

Thymeleaf 를 적용한 SSR 방식의 모놀리식 구조 웹 어플리케이션을 

AWS 의 EC2 를 사용해 배포한 서비스였습니다.

<br>

그럼 지금부터 초창기 설계에서 지금의 구조까지 어떻게 올 수 있었는지 

목차 순서대로 이야기해 보겠습니다.

<br>

<p align="right"><a href="https://github.com/BAEKER-230522/Gateway/wiki/Troubleshooting#1%EF%B8%8F%E2%83%A3-%EC%84%9C%EB%A1%A0">맨 위로⬆️</a></p>

## 2️⃣ 민감정보 관리와 CI/CD

가장 처음으로 맞닥뜨린 문제는 민감정보 암호화와 CI/CD 문제였습니다.

<br>

![3](https://github.com/BAEKER-230522/Gateway/assets/115536240/a4f59cdc-dbf1-4c6c-a094-67169eba353b)

먼저 repository 로 소스 코드를 push 할 때 

소스코드 내에 외부에 노출되면 안 되는 민감정보가 그대로 드러나는 점이 문제였습니다.

<br>

![4](https://github.com/BAEKER-230522/Gateway/assets/115536240/602a5213-c81f-4953-85d0-42d9f36e5fb1)


우리가 원했던 요구사항은 

모든 소스코드를 public 으로 공개해도 민감정보 유출 문제가 없어야 할 것,

그리고 어떠한 환경에서도 clone 으로 프로젝트를 이어나갈 수 있어야 할 것 

이 두 가지였습니다.

<br>

![5](https://github.com/BAEKER-230522/Gateway/assets/115536240/1410d70a-2db0-40e6-ac79-b6fe54d1dc8d)

결국 민감정보들을 모두 application.yaml 에 모아 

오픈 소스 라이브러리인 jasypt 로 암호화를 하고 

프로젝트의 환경변수에 복호화키를 저장하는 방식으로 문제를 해결했습니다.

<br>

![6](https://github.com/BAEKER-230522/Gateway/assets/115536240/d0de3934-6a34-4c27-8794-cafeca0579f9)


이로써 모든 소스코드를 public 으로 공개하면서 

어떤 환경이라도 복호화키만 알고 있다면 

프로젝트를 clone 해 실행시키는 것이 가능하게 되었습니다.

<br>

![7](https://github.com/BAEKER-230522/Gateway/assets/115536240/521828a5-5524-4ccd-9069-874126a8240c)

하지만 CI 를 도입하면서

action 환경에서는 복호화 키를 알 수 없기 때문에 서버 실행이 불가능했고,

결국 테스트에 실패해 repository 에 push 할 수 없는 상황이 되어버렸습니다.

<br>

문제를 해결하기 위해 git hub action 에 대해 공부했고

Repository secrets 라는 서비스를 알게 되었습니다.

<br>

![8](https://github.com/BAEKER-230522/Gateway/assets/115536240/f3466bf6-d0cd-4cc8-b92c-05e8675679f3)

이 서비스는

지금 상황처럼 application 을 실행시키기 위해

필요한 환경변수를 미리 저장해 action 환경에서 정상적으로 appliation 이 실행이 가능하게 해줬습니다.

<br>

![9](https://github.com/BAEKER-230522/Gateway/assets/115536240/bb604b99-1ef9-48bd-977c-61c900497d06)

이곳에 환경 변수를 추가하고,

CI 파일에 환경변수를 추가하는 명령어를 더해 문제를 해결했고,

<br>

이후 CD 를 적용할 때도 

docker 와 관련된 환경변수들을 추가해 

초기에 구상한 모든 요구사항을 부합시킬 수 있었습니다.

<br>

<p align="right"><a href="https://github.com/BAEKER-230522/Gateway/wiki/Troubleshooting#1%EF%B8%8F%E2%83%A3-%EC%84%9C%EB%A1%A0">맨 위로⬆️</a></p>

## 3️⃣ Solved 서버의 분리

다음으로 발생했던 문제는 크롤링 서비스로 인한 서버의 한계입니다.

<br>

BAEKER 회원의 해결한 문제수를 확인하고 알고리즘 미션을 생성하기 위해선 백준의 data 가 필요했습니다.

<br>

백준에선 공식적으로 API 를 제공하지 않았고 어느 개발자 분이 프로젝트로 구현한 Solved AC 라는 Open API 를 이용하기로 했습니다.

<br>

대부분의 data 는 Solved AC 에서 얻을 수 있었지만 특정 회원의 특정 문제 해결여부는 조회할 수 없었습니다.

결국, BAEKER 회원이 미션을 진행할 때 문제를 해결했는지 해결하지 못했는지를 알 수 없었기 때문에 백준의 크롤링도 도입하기로 했습니다.

<br>

또한 회원들의 해결한 문제 수를 주기적으로 최신화 하기 위해서 

그때 당시의 소프트웨어와 내부 아키택처 입니다.

BAEKER 를 개발한 저와 우영님은 둘 다 취업 준비생으로 소득이 없어 ASW 의 프리티어 등급의 EC2 를 사용하고 있었습니다.

모놀리식 아키텍처의 프로젝트였기 때문에 이 모든 서비스들이 하나의 서버에 포함되어있었고 
프리티어론 더이상 서버가 버티지 못해 서버가 터질 때 마다 모든 서비스들이 종료되는 분제가 발생했습니다.

이때 마침 NCP 에서 70만원 무료 크래딧을 얻을 기회가 생겨 AWS 에서 NCP 로 잠시 이전하게 되었고

우리가 겪은 문제를 해결하기 위해 정보를 수집하던 중

분산 서버에 대해 알게되 Solved 서버를 분리했습니다.

더 나아가 서비스 단위로 서버를 분리해 트래픽이 많이 발생하거나 불안정한 서버는 여러개를 띄워 보완할 수 있는 분산 서버도 본격적으로 관심을 갖게 되어

docker 를 사용한 모노레포 아키텍처에 도전하게 되었습니다.

<br>

<p align="right"><a href="https://github.com/BAEKER-230522/Gateway/wiki/Troubleshooting#1%EF%B8%8F%E2%83%A3-%EC%84%9C%EB%A1%A0">맨 위로⬆️</a></p>

## 4️⃣ SSR 방식의 모노레포

이때 당시엔 프론트 개발자가 없이

백엔드 2명이 SSR 방식으로 UI 작업까지 했었기 때문에 

모노레포로 전환하더라도 기존 UI 를 새롭게 만드는 것은 부담스러웠습니다.

<br>

![15](https://github.com/BAEKER-230522/Gateway/assets/115536240/d707d8a9-3f76-44e8-a480-dc3af13410df)

이건 저희가 사용했던 소프트웨어 아키텍처입니다.

기존에 만들었던 Thymeleaf 로 만든 웹페이지를 사용하기 위해 

API Gateway Server 대신 

MVC 패턴의 Controller 를 사용한 

View Server 를 사용하기로 했습니다.

<br><br>

먼저 요청의 가장 앞단에 Nginx 를 띄워서

SSL 인증 후 View Server 로 라우팅 시켰습니다.

<br><br>

view 서버는 권한 검사와 인증 인가를 수행하는 역할과

각의 분산 서버에 api 요청을 보내고,

비즈니스 로직의 결과를 취합해 html 을 반환하는 역할을 했었고

<br><br>

각각의 분산 서버는 RestFul 방식으로 구현해 

data 와 관련된 비즈니스 로직을 수행했습니다.

<br><br>

또 View Servier 에선

세션 인증 방식의 Spring Security 를 사용한

회원 가입과 로그인을 담당하고

회원 서버에서는 data 만 저장하도록 구현했습니다.

<br><br>

하지만 프로젝트가 계속될수록 UI 작업까지 하는 것이 너무 버거웠고, 

결국 프로젝트를 함께 할 개발자를 모집하는 공고를 게시해

프론트 엔드 개발자 정도님을 영입하게 되어 

본격적으로 RestFul 방식의 API Gateway 를 도입하기로 했습니다.

<br>

![16](https://github.com/BAEKER-230522/Gateway/assets/115536240/abc23233-b5b5-4650-9cea-528bf48d2c50)

백커는 java 기반의 Spring boot 를 사용한 서비스였던 점,

그리고 Spring Cloud 에 대한 정보가 다른 api gateway 보다 더 풍부하다고 생각했던 점으로

Spring Cloud Gateway 를 채택했습니다.

<br><br>

이때 세션 기반의 인증 작업을 유지하기 어렵다는 것을 알게 되었고,

결국 JWT 를 도입해 

유효성 검증은 API Gateway 에서, 

인증 인가는 Member Server 에서, 

JWT 복호화는 각각의 비즈니스 서버에서 담당하도록 설계했습니다.

<br><br>

그리고 JWT 가 보안에 취약하다는 문제를 해결하기 위해 

redis 를 도입해 refesh token 을 생성하는 방식으로 문제를 해결했습니다.

<br>

<p align="right"><a href="https://github.com/BAEKER-230522/Gateway/wiki/Troubleshooting#1%EF%B8%8F%E2%83%A3-%EC%84%9C%EB%A1%A0">맨 위로⬆️</a></p>

## 5️⃣ 본격적인 MSA 시작

![18](https://github.com/BAEKER-230522/Gateway/assets/115536240/e94f87d6-1144-411e-bcd5-662e0d34db8a)

SSR 방식에서 CSR 방식으로 전환 준비가 마무리되어갈 즘

미션 생성, 성공, 실패와 같은 이벤트 그리고 주기적으로 해결한 문제와 랭킹을 업데이트하는 이벤트들을 

feign 을 사용한 서버 간 api 통신 방식 이외에 

event 기반의 통신방식의 필요성을 느껴 

kafka 를 도입해 보기로 했습니다.

<br>

![19](https://github.com/BAEKER-230522/Gateway/assets/115536240/3b19ed20-79e9-4f0b-93fd-91d9694ade34)

이때까지 NCP 에서 크래딧을 최대한 아껴 쓰기 위해서 

최소 사양으로 서버를 운영하고 있었는데 

kafka 도입 이후 메모리 과부하로 인해 서버가 먹통이 되거나 다운되기 시작했습니다.

<br>

![20](https://github.com/BAEKER-230522/Gateway/assets/115536240/55d73da8-735b-49b4-81a5-fbd36d0ec7c3)

한 번에 전부 다운되는 문제를 보완하기 위해서 모노레포를 구현했지만 

서버 자체가 분리되지 않았기 때문에 

전체 서버에 영향을 미칠 경우 모든 서버가 터저버리는 문제가 발생했습니다.

<br><br>

이때마다 스케일업을 해줬었는데

얼마만큼 스케일 업을 해야 하는지 파악하기가 어려웠고,

다시 서버를 세팅할 때도 리소스가 불필요하게 많이 필요했습니다.

<br><br>

결국 본격적으로 docker 컨테이너 기반의 모노레포 아키텍처를 버리고 

Kubernetes 기반의 MSA 를 도입하기로 했습니다.

<br><br>

더욱 견고한 MSA 환경을 구축하기 위해 

Gateway 에 장애 전파 방지를 위한 서킷 브래이커를 추가했고,

Netflix Eureka 를 채택, 마이크로서버들의 디스커버리를 등록해

연결 상태를 한눈에 확인할 수 있도록 만들었습니다.

<br>

![21](https://github.com/BAEKER-230522/Gateway/assets/115536240/a06acf26-1800-4306-86a1-72a8bab2c81b)


이건 본격적으로 MSA 로 전환하기 위해 처음 생각한 아키텍처입니다.

이때는 kubernetes 를 한 번도 사용해 보지 않았고 

이해도도 낮았기 때문에 생각할 수 있었던 현실 불가능한 아키텍처입니다.

<br><br>

애초에 프리티어로는 쿠버네티스의 최소 실행 사양인 CPU 2대와 8G 를 만족시킬 수 없었고,

<br><br>

클라우드 서버가 다르다면 하나의 클러스트에 묶는 것 또한 안된다는 것을 깨닫고 

아키텍처를 새롭게 구성했습니다.

<br>

![22](https://github.com/BAEKER-230522/Gateway/assets/115536240/f9b30d4a-ef8b-4175-ab62-b01fe33b3e05)

이건 처음으로 요구사항을 만족했던 아키텍처 입니다.

<br>

NCP 에서 node 서버로 사용할 인스턴스 4대를 대여해 클러스터로 구성해 줬습니다.

<br>

<p align="right"><a href="https://github.com/BAEKER-230522/Gateway/wiki/Troubleshooting#1%EF%B8%8F%E2%83%A3-%EC%84%9C%EB%A1%A0">맨 위로⬆️</a></p>

## 6️⃣ GCP 의 GKE 로 정착 그리고 Solved 서버의 분리

잘 사용 중이던 NCP 에서 왜 GCP 로 이동했었는지,

왜 마이크로 서버 중 하나인 Solved 서버를 분리하게 되었는지 이야기해 보겠습니다.

<br>

![24](https://github.com/BAEKER-230522/Gateway/assets/115536240/1bcbb948-40ce-4994-8cf2-c67542f0fc45)

실제로 이 소프트웨어 아키텍처로 서비스를 해보니 왜 MSA 의 유지 비용이 비싸다고 하는지 이해했습니다.

<br>

이전에 받았던 70만원 크래딧은 금방 소진될 것이 예상됐고

AWS 의 EC2 로는 시작도 할 수 없는 스케일이었습니다.

<br>

결국 지속 가능한 새로운 클라우드 서비스가 필요했고 그렇게 찾아낸 것이 GCP 였습니다.

<br>

![25](https://github.com/BAEKER-230522/Gateway/assets/115536240/223c2845-0868-420c-8ed3-9b0729f58704)

GCP 는 새로 가입한 회원에게 3개월 동안 300$ 를 이용할 수 있는 크래딧을 제공해 줬습니다.

<br>

Google 은 새로운 계정을 계속해서 만드는 것이 가능했고

크래딧을 소진할 때마다 새로운 GCP 로 이전하면 

과금 없이 서비스를 지속 가능하겠다고 생각했습니다.

<br><br>

또 GCP 에서 서비스하는 GKE 를 사용하면

인스턴스 서버를 매번 직접 생성해 세팅하거나,

스케일업과 스케일 아웃을 고민하지 않아도 자동으로 지원해 줬기 때문에 

크래딧 소진 시 이동할 때 발생하는 리소스를 많이 줄일 수 있다고 생각했습니다.

<br><br>

그렇게 GKE 이전이 결정되고 

그 과정에서 Solved Server 의 크롤링이 안되는 문제가 발생했었습니다

<br><br>

특별히 소스코드를 바꾸지 않았고 실패하는 원인도 파악하기 어려웠습니다.

정확한 원인을 파악하기 위해 

EC2 와 GCE 에서 테스트용 서버를 구현해 간단한 크롤링을 시도해 봤는데

AWS 에서는 잘 작동되었지만 GCP 에서는 실패한다는 것을 확인했습니다.

<br>

![26](https://github.com/BAEKER-230522/Gateway/assets/115536240/f83dde4d-6f84-48e7-9db2-f4df884b1957)

결국 Solved 서버만 EC2 에서 별도로 분리했고,

NCP 에서 kubernetes 를 사용했던 경험으로 어렵지 않게 GKE 로 이전하게 되었습니다.

<br>

<p align="right"><a href="https://github.com/BAEKER-230522/Gateway/wiki/Troubleshooting#1%EF%B8%8F%E2%83%A3-%EC%84%9C%EB%A1%A0">맨 위로⬆️</a></p>

## 7️⃣ GKE 계정 이동시 세팅의 간소화

실제로 300$ 크래딧을 사용해 GKE 로 서비스를 해보니 

300$ 크래딧은 약 1개월 만에 소진되었고 

한 달에 한 번씩 이전을 해줘야 하는데 이때 발생되는 리소스가 불필요하게 많이 들어갔습니다.

<br>

![28](https://github.com/BAEKER-230522/Gateway/assets/115536240/29b3a715-d517-4baa-9d70-b9c92d543b0a)

계정을 만들어 GKE 와 SSH 접속용 GCE 를 대여하고, 

클러스터를 구성해 GCE 에 연결하고,

GCE 에 manifest 파일들을 하나하나 복사해 apply 해줬습니다.

<br>

그렇게 service 가 배포되면 

마이크로 서버의 소스코드에서 

Cluster ip 를 하나하나 수정하고 

git hub action runner 를 하나하나 설치해 

서비스를 배포해 줬습니다.

<br><br>

처음 계정을 이동할 때 복사를 잘못하거나 배포를 기다리는 시간을 포함해

거의 반나절이 넘는 시간을 이 작업에 소모하니

어떻게 하면 이 절차를 간소화할 수 있을지 고민하게 되었습니다.

<br>

![29](https://github.com/BAEKER-230522/Gateway/assets/115536240/603b0951-1b00-4470-8d1b-2f85c7d6eb5c)

먼저 manifest 패키지는 git repository 를 이용하기로 했습니다.

GCE 에 git 을 설치해 패키지 자체를 repository 에 저장하고,

이전할 때마다 clone 해 매우 간편하고 확실하게 패키지를 복사할 수 있게 되었습니다.

<br><br>

또 로컬 환경에서 패키지를 clone 해 새로운 서버 작업을 할 때

불편한 vim 편집기를 사용하지 않고 intellij 로 편하게 작업할 수 있는 장점까지 더해졌습니다.

<br>

![30](https://github.com/BAEKER-230522/Gateway/assets/115536240/8b491e19-90d9-4982-a1df-1d27c04b2ded)

두 번째는 Service 의 IP 변경의 간소화입니다.

이 문제는 마이크로 서버 내의 소스코드에서 Cluster IP 를 사용하지 않고 

Service 이름을 사용하는 방식으로 변경했습니다.

<br><br>

결국 가장 앞단의 Nginx 의 External IP 의 A 레코드만 수정하면 

프론트와 백엔드 모두 새로운 서버에서 추가적인 Ip 수정 없이 서비스를 작동시킬 수 있게 되었습니다.

<br>

![31](https://github.com/BAEKER-230522/Gateway/assets/115536240/abd1477a-4285-4b91-bf49-b2657c830b2b)

마지막으로 git hub action 문제는 

runner group 으로 묶어서 하나의 runner 만 GCE 에 설치하면 

그룹 내의 모든 서버들의 파이프라인이 연결될 수 있도록 개선했습니다.

<br><br>

위 3가지 개선사항을 통해 

몇 시간 소요되었던 작업을 약 30분 정도로 줄여 작업을 완료할 수 있게 되었습니다.

<br>

<p align="right"><a href="https://github.com/BAEKER-230522/Gateway/wiki/Troubleshooting#1%EF%B8%8F%E2%83%A3-%EC%84%9C%EB%A1%A0">맨 위로⬆️</a></p>

## 8️⃣ 핵사고날 아키텍처로 리팩토링 시작

많은 우여곡절 끝에 서비스 배포에 성공하게 되었고 

그동안 만들었던 소스코드를 되돌아봤습니다.

각자 개인 일정을 소화하며 개발을 진행 해왔기 때문에 개선이 필요한 부분이 보였습니다.

<br>

![33](https://github.com/BAEKER-230522/Gateway/assets/115536240/a8c1081b-400a-49cf-8e09-9c4c4def50a3)

첫 번째는 테스트 입니다.

먼저 지금까지의 단위 테스트는 

service 계층에 대해 SpringBootTest 어노테이션을 사용해 검증하고, 

통합 테스트는 server 를 실행해 포스트맨으로 검증을 했는데 

<br>

단위 테스트는 속도가 매우 느렸고,

통합 테스트는 결과를 하나하나 확인해야 돼서 불편했습니다.

<br>

![34](https://github.com/BAEKER-230522/Gateway/assets/115536240/854fefeb-2374-4925-b149-b7263da42319)

두 번째는 하나의 객체가 너무 많은 책임을 가진 점입니다.

이건 Service 객체와 Controller 객체를 작게 만들어 한 번에 캡처한 모습인데,

Service 와 Controller 계층을 도메인별로만 분리했기 때문에

너무 많은 method 가 포함돼 버렸고, 

결국 하나의 객체에 몇백 줄이 넘어가 가독성이 매우 낮아져 

점점 유지 보수가 어려워지고 있었습니다.

<br><br>

세 번째는 패키지 구조의 복잡성입니다.

프로젝트를 시작할 때 그라운드룰을 정했지만 

초기 계획에 비해 너무 커져버린 프로젝트로 인해 

새로운 객체를 생성할 때 

어느 패키지에 추가할지 애매해 그때 때 결정하다 보니 

의미가 애매하거나 중복되는 객체 또는 패키지가 생겨나게 되었습니다.

<br>

![35](https://github.com/BAEKER-230522/Gateway/assets/115536240/64bd492a-72ee-48a9-9397-d50d0f329241)

3가지 문제를 개선함과 동시에 레이어드 아키텍처에서 헥사고날 아키텍처로

대규모 리팩토링을 하기로 결정하게 되었습니다.

<br><br>

이때 초반에 만들었던 그라운드룰을 지금 상황에 맞게 새롭게 변경할 필요가 있었습니다.

패키지 구조를 정리하고, 

각 계층별 역할과 책임에 대해 새롭게 이야기하며 

repository 의 wiki 에 내용을 정리했습니다.

<br>

[🔗 패키지 구조](https://github.com/BAEKER-230522/Gateway/wiki/Ground-Rule#️-패키지-구조) <br>
[🔗 계층간 역할과 책임](https://github.com/BAEKER-230522/Gateway/wiki/Ground-Rule#️-계층간-책임-규칙)

<br>

<img width="858" alt="1" src="https://github.com/BAEKER-230522/Gateway/assets/115536240/9183fb1e-8c69-4223-bf6c-d282d9a96df7">

기존 서비스에 방해되지 않도록 리팩토링 도중 실행할 브랜치 전략도 계획했습니다.

위 사진은 기존 브랜치 전략입니다.

각자 local 브랜치에서 develop 브랜치를 pull 하고

작업이 완료되면 develop 브랜치에 merge 허고

주기적으로 main 브랜치에 merge 해 버전을 업데이트했습니다.

<br>

<img width="859" alt="2" src="https://github.com/BAEKER-230522/Gateway/assets/115536240/eb4980ba-31e4-4baa-8eb7-caca0d4e92e0">

위 사진은 리팩토링 도중 사용한 브랜치 전략입니다.

리팩토링 브랜치인 hex 를 추가했습니다.

local 브랜치에서 유지보수를 하고 작업이 완료되면 develop 와 hex 에 merge 시켜줬습니다.

hex 에서 리팩토링이 완료되면 develop 브랜치에 merge 시켜줍니다.

주기적으로 유지 보수 작업들을 hex 에 merge 해줬기 때문에 안정적으로 merge 를 할 수 있습니다.

<br>

![36](https://github.com/BAEKER-230522/Gateway/assets/115536240/91365a39-e3ac-4302-8740-66dc829ac267)

테스트 코드도 크게 리팩토링했습니다.

단위 테스트는 순수한 계층의 로직만 검증하기 위해 @SpringBootTest 어노테이션을 제거하고,

Mockito 를 사용했습니다.

<br>

통합 테스트는 포스트맨 대신 

SpringBootTest 어노테이션을 사용한 통합 환경 테스트로 변경했습니다.

<br>

![37](https://github.com/BAEKER-230522/Gateway/assets/115536240/7eab33f7-ff90-4596-bfe4-4e84c203d57f)

이건 단위 테스트의 객체 구조입니다.

목킹 하는 소스코드와 실제 검증하는 소스코드를 각각의 객체로 분리 후 상속시켜 

테스트의 가독성과 유지 보수성, 재사용성을 크게 개선했습니다.

<br>

![38](https://github.com/BAEKER-230522/Gateway/assets/115536240/f7b28e08-6a08-468f-83db-8943e1823179)

예시로 My Study 객체를 생성하는 use case 인터페이스입니다.

호출할 수 있는 메서드는 총 3개로 

우측 하단의 test 객체는 호출할 수 있는 메서드 별로 생성했습니다.

<br>

![39](https://github.com/BAEKER-230522/Gateway/assets/115536240/c5a4bc99-b068-4543-940f-e52aa52d8431)

예시로 테스트 객체 중 초대 메서드를 검증하는 소스코드를 보겠습니다.

검증하기 위한 객체만 `InjectMocks` 로 의존성 주입을 하고

목킹용 객체인 My Study Create Mock 을 상속받아 

`@BefoeEach` 에서 부모 객체의 모킹 메서드를 호출해 모킹 코드와 테스트 코드를 분리했습니다.

<br>

![40](https://github.com/BAEKER-230522/Gateway/assets/115536240/571e9bed-83d4-4702-b61c-d61765d7e07c)

목킹 객체는 또 2개로 나눠

해당 UseCase 에서만 사용되는 의존성은 Service 목으로,

여러 객체에서 사용되는 의존성은 Global 목 객체로 나눠 재사용성을 높였습니다.

<br>

![41](https://github.com/BAEKER-230522/Gateway/assets/115536240/297a3dac-56d3-48c0-add1-ec3119853923)

이렇게 순수 검증 로직만 test 객체에 남길 수 있게 되었고 

다양한 경우의 수를 가독성 좋게 검증할 수 있게 되었습니다.

<br>

<p align="right"><a href="https://github.com/BAEKER-230522/Gateway/wiki/Troubleshooting#1%EF%B8%8F%E2%83%A3-%EC%84%9C%EB%A1%A0">맨 위로⬆️</a></p>

## 9️⃣ GCP 할당량 초과 문제

마지막으로 GCP 의 할당량이 초과되어

더 이상 새로운 서비스를 확장할 수 없는 문제를 겪었던 이야기를 해보겠습니다.

<br>

![43](https://github.com/BAEKER-230522/Gateway/assets/115536240/b0bb5ce5-4e7a-48a4-a530-16472362136b)

코드 리팩토링을 진행하던 도중 새로운 pod 가 배포되지 않고 pending 상태로 멈춰버리는 문제가 발생했습니다.

원인을 파악해 보니 GCP 무료 계정의 할당량을 모두 사용해 더 이상 서비스를 배포할 수 없게 된 것이었습니다.

<br>

더 이상 하나의 GCP 계정으로는 BAEKER 의 확장이 불가능한 상황이었고

소프트웨어 아키텍처의 대대적인 수정이 불가피했습니다.

<br>

그렇게 해서 새로운 아키텍처로의 수정이 시작됐습니다.

<br>

![44](https://github.com/BAEKER-230522/Gateway/assets/115536240/ef323a9b-cc5b-4bf8-9e6e-4859a4fe8fd9)

먼저 첫 번째 아키텍처 입니다.

게이트웨이와 모니터링, DB 를 하나의 Cluster 로 묶고,

유레카 서버와 비즈니스 서버를 묶는 방법입니다.

<br><br>

첫 번째 아키텍처는 비즈니스 서버들이 Cluster IP 타입으로 띄워지게 되면 

Gateway 에서 비즈니스 서버에 접근할 수 없었기 때문에 실패했습니다.

<br><br>

Eureka 는 client 서버의 ip 정보를 저장할 뿐 라우팅 시켜주지는 않기 때문에 

결국 Gateway 에서 마이크로 서버로 접근이 가능한 구조가 필요했습니다.

<br>

![45](https://github.com/BAEKER-230522/Gateway/assets/115536240/fb0e1004-2c7a-4082-85ab-d1ca4488a47f)

첫 번째 문제점을 보완한 두 번째 아키텍처 입니다.

Eureka 를 Gateway 쪽 클러스터에 포함시키고,

비즈니스 서버용 클러스터를 두개로 나누고 

각 클러스터에 nginx 를 사용해 gateway 로부터 받은 요청을 한 번 더 라우팅 시키는 방법입니다.

할당량이 부족할 것으로 보여 그림과 같이 클러스터를 한 번 더 나누게 되었습니다.

<br><br>

이 방법은 각 마이크로 서버에서 Eureka Client 로 등록되어 있기 때문에 

Gateway 에서 nginx 쪽으로 요청을 라우팅 시키지 못했고,

결국 Cluster IP 타입으로 서비스 중인 서버에 접근하지 못해

요청 라우팅이 실패해 이 아키텍처도 사용 불가능하다고 판단했습니다.

<br>

![46](https://github.com/BAEKER-230522/Gateway/assets/115536240/8bd48583-c63f-43f1-ab77-4915f27768f8)

게다가 Git Organization 의 무료 버전에서는 

git hub action 의 runner 그룹을 하나밖에 생성하지 못했고,

runner 의 파이프라인도 하나밖에 설정하지 못하는 문제가 있어서 

라우팅이 가능하다 했더라도 유지 보수성이 매우 떨어지는 방법이었습니다.

<br>

![47](https://github.com/BAEKER-230522/Gateway/assets/115536240/c0194f90-171c-43af-8c4d-5b0697590b23)

마지막으로 구상한 소프트웨어 아키텍처 입니다.

가장 앞단의 Gateway 는 쿠버네티스를 사용한 GKE 가 아닌 GCE 를 사용했습니다.

다시 Docker 기반의 컨테이너 배포 형식으로 돌아가고 DB 와 모니터링 서버를 Docker 컨테이너로 띄웠습니다.

<br><br>

GKE 에 비해 매우 저렴한 GCE 는 GKE 계정보다 이전 주기도 매우 느렸고,

image 를 최신화할 일도 적은 서버들을 그룹으로 묶게 되었습니다.

물론 서버 이전을 위한 도커파일, 쉘스크립트를 포함한 패키지도 

git repository 로 관리 하고 있습니다.

<br><br>

image 의 업데이트가 빈번한 비즈니스 서버들은 GKE 로 묶었습니다.

또 각 service 는 Load balancer 타입으로 띄워 

Gateway 에서 접근이 가능하도록 만들고,

Runner Group 으로 묶어 편리한 이전이 가능하도록 만들어줬습니다.

<br><br>

GCP 에서 작동되지 않는 Solved 서버는 그대로 EC2 에 위치시키고,

EC2 사양으로 실행할 수 없는 kafka 는 GCE 에서 실행시킬 수도 있었지만,

NCP 크래딧이 조금 남아있어서 크래딧을 전부 소진시키기 위해 NCP 에서 실행시켰습니다.

<br>

![48](https://github.com/BAEKER-230522/Gateway/assets/115536240/61cf0020-c102-4cbe-a5ae-0e85576e6724)


이 방법으로 서버는 다시 정상적으로 서비스될 수 있었고,

이전보다 더 확장성이 높아진 모습으로 개선되었습니다.

이렇게 많은 고민들과 시행착오들을 끝으로 지금의 아키텍처에 이르게 되었습니다.

<br>

<p align="right"><a href="https://github.com/BAEKER-230522/Gateway/wiki/Troubleshooting#1%EF%B8%8F%E2%83%A3-%EC%84%9C%EB%A1%A0">맨 위로⬆️</a></p>

## 🔟 마치며

BAEKER 프로젝트를 진행하면서 많은 문제를 마주하고 절망하며 

문제를 해결하고, 목표를 달성할 때마다 말로 설명할 수 없는 기쁨과 쾌감을 느꼈습니다.

<br>

이 과정에서 어떠한 문제점을 만나더라도 포기하지 않았습니다.

사실 포기하더라도 완전한 포기가 아닌 차선을 선택하더라도 문제를 해결했기 때문에 지금까지 프로젝트를 진행할 수 있었습니다.

<br>

프로젝트를 진행하면서 가장 어려웠던 점은 우리가 아무것도 모른다는 무력감 이였습니다.

주변에 질문을 하거나 조언을 구할 선임이 없었기 때문에 지금 향하는 방향성에 대해 항상 불안한 마음으로 도전해 왔습니다.

<br>

너무 답답할 땐 개발자 커뮤니티에 질문을 하거나 메일을 보내보기도 했지만 보통 원활한 대화가 되지 못했고 가끔 도움을 주는 조언 하나하나에 매우 소중하고 감사한 마음으로 프로젝트를 진행 해왔습니다.

<br>

그렇기 때문에 동료의 소중함과 좋은 개발 문화를 만들고 그것을 지키려는 노력을 하는 개발자의 마음을 매우 공감하게 되었습니다.

<br>

앞으로 어떤 조직에 들어가거나 어떤 프로젝트를 진행하더라도

동료가 믿을 수 있는, 그리고 동료를 믿을 수 있는 개발자가 되고 싶다고 다짐했습니다.

<br>

끝까지 읽어주셔서 감사합니다.

<p align="right"><a href="https://github.com/BAEKER-230522/Gateway/wiki/Troubleshooting#1%EF%B8%8F%E2%83%A3-%EC%84%9C%EB%A1%A0">맨 위로⬆️</a></p>

<br>
