<br>

# 🗂️ 패키지 구조
- 컨밴션에 맞춰서 패키지 구조를 생성합니다.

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

1. **GKE - 비즈니스 마이크로 서버 담당**
  - `myService.my_app.yaml`
    - deployment 를 배포하는 manifest 파일 입니다.
    - 유지 보수에 사용되는 파일입니다.
  - `run.sh`
    - git hub acction CD 에서 실행시킬 쉘스크립트 파일 입니다.
    - deployment 를 삭제하고 my_app.yaml 을 실행시키는 명령어가 포함되어있습니다.
  - `setting.my_app.yaml`
    - deployment 와 service 를 배포하는manifest 파일 입니다.
    - 클러스터를 최초로 세팅할 때만 사용되는 파일입니다.

```yaml
kube:
  myServer: my_app.yaml, run.sh
  setting: my_app.yaml
```

<br>


2. **GCE - gateway, 모니터링, DB 담당**

  - `run.sh`
    - 실행중인 컨테이너와 이미지를 삭제하고 최신화된 이미지를 실행시키는 쉘스크립트 입니다.

```yaml
docker:
  myServer: run.sh
```

<br>
<br>
<br>

# 🗂️ 계층간 책임 규칙
- 계층간 역할과 책임에 맞는 코드만 작성합니다.
- 계층 내에선 책임별로 코드를 분리해 결합도를 낮춥니다.

### 01 Controller 계층의 역할과 책임

1. HTTP 요청을 java 객체로 매핑
2. 입력 유효성 검증
    - Controller 에서 제시한 요청 조건을 만족하는지 검증한다.
    
    ```yaml
    # Ex)
    - 제시하는 Type 에 맞는 data 를 입력했는지
    - 필수적으로 필요한 data 를 누락하지 않았는지
    ```
    
3. UseCase 호출
4. UseCase 응답을 HTTP 로 매핑 후 반환

<br>

### 02 Service 계층의 역할과 책임

1. 트랜젝션 관리
2. 비즈니스 규칙 검증
    - 요구사항에 부합하는 제한 조건을 만족하는지 검증한다.
    
    ```yaml
    # Ex)
    - 스터디 가입시 백준 id 에 연동된 상태인지 검증
    - 개인정보 수정시 수정자가 계정의 주인인지 검증
    ```
    
3. 모델 상태 조작
    - Doamin 객체의 상태 조작 method 를 호출해 상태를 변경시킨다.
4. data 의 CRUD 요청
    - persistence out 포트를 호출해 CRUD 를 요청한다.

<br>

### 03 Domain 계층의 역할과 책임

1. BaseEntity 상속받기
    - Entity 객체라면 기본적으로 포함되는 값을 정의하는 BaseEntity 를 상속받아 감춘다.
    
    ```yaml
    # Ex)
    
    1. BaseEntity
      - id
      - createDate
      - modifyDate
    
    2. Member extends BaseEntity
      - username
      - nickname
    ```
    

2. 필드 감추기
    - 모든 필드값은 private 로 외부에서 접근, 조작할 수 없도록 한다.
3. 데이터 조회
    - `@Getter` 사용
4. 데이터 수정
    - 목적에 맞는 method 를 생성해 개별 필드를 수정할 수 없도록 한다.
    - 생성과 수정은 `@Builder` 사용


<br>
<br>
<br>

# 🗂️ 커밋 메시지
```yaml
feat: 새로운 기능 추가
test: 테스트 코드 생성
fix: 버그 수정 또는 코드 삭제

docs: 문서 수정
etc: 그 외 자잘한 수정
```

<br>