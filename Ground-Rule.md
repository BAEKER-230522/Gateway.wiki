# 🗂️ 패키지 구조

### 01 핵사고날 아키텍처
```yaml
myServer:
  
  global:
    config:
    exception:
    jwt:
    # ...
  
  myDomain:
    adapter:
      in:
        web: CreateController, ModifyController ...
        api: QueryController, ModifyController ...
        reqDto: CreateReqDto ...
        resDto: resDto ...
      out:
        persistence: QueryRepositoryAdapter (QueryDsl 구현체) ...
        reqDto: ModifyReqDto ...
        resDto: ModifyResDto ...
      
    domain:
      myDomain: MyDomain ...
      
    application:
      service: CreateService, ModifyService ...
      port:
        in: CreateUseCase, ModifyUseCase ...
        out: RepositoryPort, feignClient ...
```

<br>

### 02 인프라 패키지 구조
1. GKE
  - my_app.yaml : deployment 를 배포하는 manifest 파일 입니다.
  - run.sh : git hub acction CD 에서 실행시킬 쉘스크립트 파일 입니다.
```yaml
kube:
  myServer: my_app.yaml, run.sh
  setting: my_app.yaml
```

# 🗂️ 계층간 책임 규칙

### 01 Controller 계층

### 02 Service 계층

### 03 Domain 계층


# 🗂️ 커밋 메시지
```yaml
feat: 새로운 기능 추가
test: 테스트 코드 생성
fix: 버그 수정 또는 코드 삭제

docs: 문서 수정
etc: 그 외 자잘한 수정
```