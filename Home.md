このツールにWikiにするような大層な内容はないのでメモにする

マイリスト取る方法

```javascript
fetch("https://nvapi.nicovideo.jp/v1/users/me/mylists?sampleItemCount=3", {
  "headers": {
    "x-frontend-id": "6",
    "x-frontend-version": "0",
    "x-niconico-language": "ja-jp"
  },
  "referrer": "https://www.nicovideo.jp/",
  "referrerPolicy": "strict-origin-when-cross-origin",
  "body": null,
  "method": "GET",
  "mode": "cors",
  "credentials": "include"
});

fetch("https://nvapi.nicovideo.jp/v1/users/me/mylists/73097806?pageSize=100&page=1", {
  "headers": {
    "x-frontend-id": "6",
    "x-frontend-version": "0",
    "x-niconico-language": "ja-jp"
  },
  "referrer": "https://www.nicovideo.jp/",
  "referrerPolicy": "strict-origin-when-cross-origin",
  "body": null,
  "method": "GET",
  "mode": "cors",
  "credentials": "include"
});
```