
<br>

### 1️⃣ Slack 설정하기

<br>

**원하는 Slack Channel 에 `Incoming WebHooks` 를 설치합니다.**

<br>

![image](https://user-images.githubusercontent.com/76927397/168935721-30976ade-b5b5-47dd-8872-344ac14d871e.png)

<br>

**필요한 설정을 하고 URL은 잘 기억해둡니다**

<br>

![zen4](https://user-images.githubusercontent.com/76927397/168936099-02c46b90-c6af-4a73-aef8-df3b02cab27f.JPG)


<br>


### 2️⃣ Lambda 함수 만들기

<br>

**프로젝트를 다운 받고 zip 파일을 AWS Lambda 에 등록합니다.**

<br>

**API GateWay로 http api 를 생성해줍니다**

- Api Gateway 엔드포인트(url) 을 잘 기억해줍시다.

<br>

### 3️⃣ 환경변수 설정하기

<br>

**현재까지는 다음과 같은 환경변수들이 있습니다.**

- 람다 콘솔의 `구성=>환경변수` 에서 설정할 수 있습니다.

- 웹훅 변수를 제외하고는 모두 `콤마`로 구분하여 여러 속성을 적용시킬 수 있습니다.


```
[필수 환경변수]
WEBHOOK_URL: 슬랙 WebHook URL 등록
ALERT_PIPELINES: 알림을 줄 이슈 파이프라인의 명칭

[선택 환경변수]

ALERT_PIPELINES_ALIAS: 파이프라인에 대한 별칭으로 ALERT_PIPELINES의 순서에 맞춰서 입력
REPO: 한 워크스페이스에 여러 리포지토리를 사용해서 구분을 주고 싶을 경우 입력
REPO_ALIAS: 각 저장소의 별칭
```

<br>

![zen5](https://user-images.githubusercontent.com/76927397/168936884-28649623-30b8-4914-a1a8-705f8c4cbcf2.JPG)

<br>

### 4️⃣ 원하는 저장소와 연동하기

<br>

**젠허브 관리 페이지에서 저장소와 람다 함수 트리거를 연결해줍니다.**

<br>

![zen6](https://user-images.githubusercontent.com/76927397/168937254-6b4d3abd-e412-4c5e-842b-1d07237992cc.JPG)

<br>

### 5️⃣ 사용하기

<br>

**알림이 잘 오나 테스트해봅시다.**

![image](https://user-images.githubusercontent.com/76927397/168937442-75a98f88-aa91-4103-9198-75f465d2a983.png)
