
## 문제상황

<br>

**아래 이미지 처럼 이슈를 발행하고 1:1로 Pull-Request를 만들어 리뷰 받고 합쳐나가는 식으로 작업하고자 하였음**

![jen1](https://user-images.githubusercontent.com/76927397/169547269-166505fe-f50d-4f97-936e-7ca3d1b10484.JPG)

<br>

<br>

**알림에 문제는 없지만 파이프라인이 이동될 때 묶여있는 Pull-Request도 이슈 취급되어 세트로 알림이 오게된다.**

![jon2](https://user-images.githubusercontent.com/76927397/169547718-9456488b-d7ec-46e4-97b5-90f972e924ec.JPG)


<br>

<br>


## 해결해보기

<br>

**1. 이벤트 발생 응답 데이터에 구분지을 수 있는 의미있는 정보가 있을 것이다.**

당연히 파이프라인 이벤트 발생 시 제공되는 데이터 포맷에 이슈와 PR을 구분지을만한 의미있는 정보가 있을 것이라 생각했으나..

<br>

![zonzon](https://user-images.githubusercontent.com/76927397/169549353-4547fbd1-4a91-498c-b8dc-5930ff534754.png)

<br>

그나마 구분지어줄 것이라고 기대되었던 리소스 경로 마저 issues 로 구분지어졌기 때문에 이슈와 pr을 전혀 구분지을 방법이 없었다.

<br>

**2. 무식하게 해결하기**

![curl1](https://user-images.githubusercontent.com/76927397/169550685-8595054a-3ff9-4b5f-a750-cf656996db1b.JPG)
![curl2](https://user-images.githubusercontent.com/76927397/169550700-123b40a4-5f29-48be-9daa-0f373564b913.JPG)

<br>

Pull-request 의 경우 `/issues` 라는 리소스 컬렉션으로 구분지어져서 요청해도 `/pull` 로 `redirect` 되어 처리되고 있음을 발견하게 되었다.

따라서 `github_url` 에 대해 axios head 요청을 보내고 302라면 메시지를 보내지 않도록 하는 처리를 추가할 것이다.

<br>

```javascript
const checkPullRequest = (github_url) => {
  return axios
    .head(github_url,{
      maxRedirects: 0,
      validateStatus: function (status) {
        return status >= 200 && status <= 302;
}
    })
    .then((response) => {
      return response.status === 302 ? true : false;
    })
    .catch((error) => {
      return false;
    });
};
```

<br>

`redirect` 횟수를 0으로 제한해 302를 얻을 수 있게 한 뒤 302를 `.then` 에서 얻기 위한 처리를 해주었다.

<br>

![zonzonzon](https://user-images.githubusercontent.com/76927397/169564874-cc54941d-0f86-488f-982c-d51b63c76ec0.JPG)

<br>

이제 `Pull Request`를 제외하고 이슈의 파이프라인 이동에 대해서만 알림 메시지가 오는 것을 확인할 수 있다!