링크 프리뷰에 대해서 알아보고자 합니다.

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FdoszNi%2FbtqO6hrEsN3%2FG2yCx6WxYtGnRYFoPWvZpk%2Fimg.png" width="400" height="400"/>

링크 프리뷰는 url 값만 노출이 되는 경우 어떤 링크인지 파악하는 것이 어려움을 해결하기 위해 링크 안의 내용을 미리 짐작할 수 있도록 이미지, 제목 설명 문구를 함께 노출치켜주는 것입니다.

그리고 이렇게 미리 보기 화면을 구성할 수 있도록 해주는 Meta를 오픈 그래프라고 합니다.

오픈 그래프 프로토콜은 페이스북에서 처음 만들어졌고, 간편함으로 인해 네이버 블로그와 카카오톡 등 많은 플랫폼에서 널리 사용하고 있습니다.

구성 태그로는 og:url(링크될 URL), og:type(웹인지 앱인지 타입 지정), og:title(해당 링크의 제목), og:description(설명), og:image(썸네일 이미지)가 있습니다.

링크 프리뷰를 구현하기 위해 **Html Metadata Parser npm 모듈**을 사용하게 되었습니다.

**Html Metadata Parser npm 모듈**의 **parse**함수를 통해 오픈 그래프를 얻으려는 url을 매개변수로 전달하면 결과값으로 다음의 객체 형식을 얻을 수 있습니다.

```jsx
const { parser } = require('html-metadata-parser');

parser('https://www.youtube.com/watch?v=eSzNNYk7nVU').then(result=>{
   console.log(JSON.stringify(result, null, 3));
});

// result

{
   "og": {
      "site_name": "YouTube",
      "url": "https://www.youtube.com/watch?v=eSzNNYk7nVU",
      "title": "Rebuilding iOS 15 with Tailwind CSS",
      "image": "https://i.ytimg.com/vi/eSzNNYk7nVU/maxresdefault.jpg",
      "description": "In this video, I'll show you how to rebuild the new Notification Summary UI from iOS 15 using Tailwind CSS.Source code: https://play.tailwindcss.com/kY4LYXwsNZ",
      "type": "video.other"
   },
   "meta": {
      "title": "Rebuilding iOS 15 with Tailwind CSS",
      "description": "In this video, I'll show you how to rebuild the new Notification Summary UI from iOS 15 using Tailwind CSS.Source code: https://play.tailwindcss.com/kY4LYXwsNZ"
   },
   "images": []
}
```

**Html Metadata Parser npm 모듈**의 결과값을 이용해 링크 프리뷰에 출력할 데이터를 정재해 클라이언트에 출력하면 링크 프리뷰 완성!!

## Reference

[웹사이트 링크 프리뷰/오픈 그래프란? (tistory.com)](https://6u2ni.tistory.com/22)

[html-metadata-parser - npm (npmjs.com)](https://www.npmjs.com/package/html-metadata-parser)