# API DOCS

**Description**

API의 Response는 아래의 형식을 갖습니다.
각 항목의 Response Body는 위의 data 필드에 위치합니다.

```json
{
	"status": "Integer",
	"message": "String",
	"data": "Object"
}
```

## INDEX

- [template](#template)
- [Auth](#auth)
  - AuthenticationCode (인증 코드 발급)
  - KakaoSocialLogin (카카오 소셜 로그인)
  - RegenerateAccessToken (액세스 토큰 재발급)
- [Log](#log)
  - SaveLog (로그 저장 및 임시저장)
  - GetLogMusic (로그 뮤직 조회)
  - GetLogRecord (로그 레코드 조회)
  - GetLogPlay (로그 재생 조회)
  - GetFullLog (로그 전체 조회)
  - DeleteLog (로그 삭제)
  - UpdateLog (로그 수정)
  - GetTempLogs (임시저장 로그 정보 조회)
  - GetMonthCalenderInfo (월별 캘린더 로그 정보 조회)
  - GetDayCalenderInfo (일별 캘린더 로그 정보 조회)
  - UpdateRepresentationImage (대표이미지 설정 및 변경)
  - GetPopulatedFilter (마이플레이리스트 필터 활성화 여부 조회)
  - GetRecordCountByFilter (마이플레이리스트 필터별 기록 개수 조회)
  - GetMyPlaylistByFilter (마이플레이리스트 필터 결과 조회)


- [Music](#music)
  - Spotify-SearchMusic (Spotify 음악 검색)
  - Custom-SearchMusic (Custom 음악 리스트 검색) 
  - Custom-SearchMusic (Custom 음악 단일 검색)
- [Image](#image)
  - DeleteImage (단일 이미지 삭제)
- [Youtube](#youtube)
  - SearchYoutubeVideos (유튜브 영상 검색)


---

### template

- Description

- 기본 정보

|method|URL|
|---|------|
|GET|/example|

- 요청

**Header**

|name|description|required|
|----|--------|---|
|Authorization|Authorization: Bearer ${Access_Token}<br>인증 토큰|O|

- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|id|Long|고유 Id|O|
|expires_in|Integer|액세스 토큰 만료 시간(초)|O|

- Sample

**Request**

```shell
curl -v -X GET "https://url/example"\n
    -H "Authorization: Bearer ${ACCESS_TOKEN}"
```

**Response**

```json
HTTP/1.1 200 OK
{
    "id": 1,
    "expires_in": 3600
}
```

---

### Auth

1. AuthenticationCode (인증 코드 발급)

- 기본 정보

|method|URL|
|---|------|
|GET|https://kauth.kakao.com/oauth/authorize?client_id=c1d39c53d7e699b953e18388cd19e338&redirect_uri=http://musiclog.site/kakao/callback&response_type=code|

- Sample

**Request**

```shell
curl -v -X GET "https://kauth.kakao.com/oauth/authorize?client_id=c1d39c53d7e699b953e18388cd19e338&redirect_uri=http://musiclog.site/kakao/callback&response_type=code"\n
```

> 카카오 로그인, 동의 항목 체크 후 url에 인증 코드가 나타납니다. 주어진 URL에서 code 뒤에 있는 값이 인증 코드입니다. 

> http://musiclog.site/kakao/callback?code=NZVXjRtHluv-qu9UMQ_bk3cNzoAXCnz3PZF_BJ2UCe8fB6khakma_NgGvhvLNrKw8V6uGgorDR4AAAGJ5UQUwg



2. KakaoSocialLogin (카카오 소셜 로그인)

- 기본 정보

|method|URL|
|---|------|
|POST|http://musiclog.site/api/auth/kakao|

- 요청

**Header**

|name|description|required|
|----|--------|---|

**Body**

|name|type|description|required|
|----|----|--------|---|
|authorizationCode|String|카카오 인증 코드|O|

- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|status|int|상태 코드|O|
|message|String|상태 메시지|O|
|data|Object|응답 데이터|O|
|accessToken|String|액세스 토큰|O|
|refreshToken|String|리프래쉬 토큰|O|
|grantType|String|권한 부여 방식|O|
|expiresIn|Long|액세스 토큰 만료시간(초)|O|


- Sample

**Request**

```shell
curl -v -X POST "http://musiclog.site/api/auth/kakao"\n
```

```json
{
    "authorizationCode": "eIPizBzsA-ynONPqv5fmXJLPe5fN-e-ulIH0GaLRZA3tONL6nn03Fr7U0_wMqud4fTv9cwo9c5sAAAGJ5R4CEw"
}
```

**Response**

```json
HTTP/1.1 200 OK
{
    "status": 200,
    "message": "로그인 완료",
    "data": {
        "accessToken": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiIxIiwidG9rZW5UeXBlIjoiYWNjZXNzIiwiZXhwIjoxNjkxNzY3OTMyfQ.-q-nkyq--gcdne0YYcBO00DYQgJMcxdTM2Q704wbk1yTWU-l3KH0rorl0sQNbNCpipD94XNG01XNGL7ukUTQTw",
        "refreshToken": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiIxIiwidG9rZW5UeXBlIjoicmVmcmVzaCIsImV4cCI6MTY5MjM3MDkzMn0.2314QJkK2Gk6NsZ7HckOIxAJj4mgA7vB7x36UaVSKp9ZQjLcr_ZPzhOlc3YwjzbKvRARkvGiyYtUGGhL3LiFdw",
        "grantType": "Bearer",
        "expiresIn": 1800
    }
}
```

**Response**

```json
HTTP/1.1 500 INTERNAL_SERVER_ERROR - (로그인실패)
{
    "status": 500,
    "message": "서버 내부 오류입니다."
}
```

3. RegenerateAccessToken (액세스 토큰 재발급)
- 기본 정보

|method|URL|
|---|------|
|POST|http://musiclog.site/api/auth/token|

- 요청

**Header**

|name|description|required|
|----|--------|---|

**Body**

|name|type|description|required|
|----|----|--------|---|
|refreshToken|String|리프래쉬 토큰|O|

- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|status|int|상태 코드|O|
|message|String|상태 메시지|O|
|data|Object|응답 데이터|O|
|accessToken|String|액세스 토큰|O|


- Sample

**Request**

```shell
curl -v -X POST "http://musiclog.site/api/auth/token"\n
```

```json
{
    "refreshToken": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiIxIiwidG9rZW5UeXBlIjoicmVmcmVzaCIsImV4cCI6MTY5MjM3MDkzMn0.2314QJkK2Gk6NsZ7HckOIxAJj4mgA7vB7x36UaVSKp9ZQjLcr_ZPzhOlc3YwjzbKvRARkvGiyYtUGGhL3LiFdw"
}
```

**Response**

```json
HTTP/1.1 200 OK
{
    "status": 200,
    "message": "액세스 토큰 재발급 완료",
    "data": {
        "accessToken": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiIxIiwidG9rZW5UeXBlIjoiYWNjZXNzIiwiZXhwIjoxNjkxNzY4NDYwfQ.FRckIREw-55Tz0JroTfFBtvmsm4G-q1Jo81yiWiXIwzYf7uRJl0G1D5jfUExwbNkT7w5PHATufEqEOtLjF_s0g"
    }
}
```

**Response**

```json
HTTP/1.1 401 UNAUTHORIZED
{
    "status": 401,
    "message": "유효하지 않은 리프레시 토큰입니다."
}
```

**Response**

```json
HTTP/1.1 401 UNAUTHORIZED
{
    "status": 401,
    "message": "이미 만료된 리프레시 토큰입니다."
}
```

---


### Log
1. SaveLog (로그 저장 및 임시저장)

- 기본 정보

|method|URL|
|---|------|
|POST|http://musiclog.site/api/log|

- 요청

**Header**

|name|description|required|
|----|--------|---|
|Authorization|Authorization: Bearer ${Access_Token}<br>인증 토큰|O|
|Content-Type|multipart/form-data|O|


**Body**

|name|type|description|required|
|----|--------|---|---|
|images|Object|이미지|O|
|saveLogRequestDto|Object|로그 저장 dto|O|

**images**
|name|type|description|required|
|----|--------|---|---|
|images|Object|파일 이름|O|

**saveLogRequestDto**
|name|type|description|required|
|----|--------|---|---|
|spotifyId|String|스포티 파이 id(스포티파이 음악일 때)|X|
|location|String|위치|X|
|record|String|기록|X|
|review|String|리뷰|X|
|videoId|String|유튜브 영상 id|X|
|title|String|유튜브 영상 제목|X|
|channelTitle|String|유튜브 채널 이름|X|
|publishedAt|String|유튜브 영상 게시일|X|
|data|LocalDate|날짜|O|
|temp|boolean|임시저장 여부(false이면 완전저장, true이면 임시저장)|O|
|feeling|String|감정|O|
|time|String|시간|O|
|weather|String|날씨|O|
|season|String|계절|O|
|name|String|노래 제목(커스텀 음악일 때)|X|
|imageUrl|String|커스텀 음악 이미지 url(커스텀 음악일 때)|X| 
|artist|String|아티스트(커스텀 음악일 때)|X| 
|MusicType|String|음악 타입|O|


- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|status|int|상태 코드|O|
|message|String|상태 메시지|O|
|data|Object|응답 데이터|O|

**data**

|name|type|description|required|
|----|----|--------|---|
|logId|long|로그 번호|O|

- Sample

**Request**
ex) 커스텀 음악
```shell
curl -v -X POST "http://musiclog.site/api/log" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -F 'saveLogRequestDto={
    "spotifyId": null,
    "location": null,
    "record": null,
    "review": null,
    "videoId": null,
    "title": null,
    "channelTitle": null,
    "publishedAt": null,
    "date": "2023-08-22",
    "temp": true,
    "feeling": "EXCITEMENT",
    "time": "MORNING",
    "weather": "SUNNY",
    "season": "SPRING",
    "name": "김",
    "artist": "김",
    "imageUrl": "images/asdf",
    "musicType": "CUSTOM"
}' \
  -F 'images=@수달.jpeg' \
  -F 'images=@수.jpeg'
```

ex) 스포티파이 음악
```shell
curl -v -X POST "http://musiclog.site/api/log" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -F 'saveLogRequestDto={
    "spotifyId": "5sdQOyqq2IDhvmx2lHOpwd",
    "location": null,
    "record": null,
    "review": null,
    "videoId": null,
    "title": null,
    "channelTitle": null,
    "publishedAt": null,
    "date": "2023-08-22",
    "temp": false,
    "feeling": "EXCITEMENT",
    "time": "MORNING",
    "weather": "SUNNY",
    "season": "SPRING",
    "name": null,
    "artist": null,
    "imageUrl": null,
    "musicType": "SPOTIFY"
}' \
  -F 'images=@수달.jpeg' \
  -F 'images=@수.jpeg'
```


**Response**

```json
HTTP/1.1 201 Created
{
    "status": 201,
    "message": "로그 저장 완료",
    "data": {
        "logId": 1
    }
}
```

2. GetLogMusic (로그 뮤직 조회)

- 기본 정보

|method|URL|
|---|------|
|GET|http://musiclog.site/api/log/{logId}/music|

- 요청

**Header**

|name|description|required|
|----|--------|---|
|Authorization|Authorization: Bearer ${Access_Token}<br>인증 토큰|O|

**PathVariable**

|name|type|description|required|
|----|----|--------|---|
|logId|long|로그 번호|O|

- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|status|int|상태 코드|O|
|message|String|상태 메시지|O|
|data|Object|응답 데이터|O|

**data**

|name|type|description|required|
|----|----|--------|---|
|albumImageUrl|String|앨범 이미지 url|O|
|artists|List<String>|아티스트명|O|
|name|String|노래 제목|O|
|review|String|리뷰|O|
|feeling|String|감정|O|
|time|String|시간|O|
|weather|String|날씨|O|
|location|String|위치|O|
|date|LocalDate|로그 작성 날짜|O|


- Sample

**Request**
```shell
curl -v -X GET "http://musiclog.site/api/log/{logId}/music" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" 
```


**Response**

```json
HTTP/1.1 200 OK
{
    "status": 200,
    "message": "로그(MUSIC 정보) 조회 완료",
    "data": {
        "albumImageUrl": "https://i.scdn.co/image/ab67616d0000b2736ca5c90113b30c3c43ffb8f4",
        "artists": [
            "Eminem",
            "Dina Rae"
        ],
        "name": "Superman",
        "review": null,
        "feeling": "EXCITEMENT",
        "time": "MORNING",
        "weather": "SUNNY",
        "location": null,
        "date": "2023-08-22"
    }
}
```

3. GetLogRecord (로그 레코드 조회)

- 기본 정보

|method|URL|
|---|------|
|GET|http://musiclog.site/api/log/{logId}/record|

- 요청

**Header**

|name|description|required|
|----|--------|---|
|Authorization|Authorization: Bearer ${Access_Token}<br>인증 토큰|O|

**PathVariable**

|name|type|description|required|
|----|----|--------|---|
|logId|long|로그 번호|O|

- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|status|int|상태 코드|O|
|message|String|상태 메시지|O|
|data|Object|응답 데이터|O|

**data**

|name|type|description|required|
|----|----|--------|---|
|record|String|기록|O|
|fileUrls|List<String>|이미지 파일 url|O|


- Sample

**Request**
```shell
curl -v -X GET "http://musiclog.site/api/log/{logId}/record" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" 
```


**Response**

```json
HTTP/1.1 200 OK
{
    "status": 200,
    "message": "로그(RECORD 정보) 조회 완료",
    "data": {
        "record": null,
        "fileUrls": [
            "https://s3.ap-northeast-2.amazonaws.com/music-log-bucket/images/e084310e-d8ba-4915-a872-ca709071f4fe수달.jpeg",
            "https://s3.ap-northeast-2.amazonaws.com/music-log-bucket/images/27cba092-3f35-48a8-bb4f-41ed7f944f54달.jpeg",
            "https://s3.ap-northeast-2.amazonaws.com/music-log-bucket/images/7e4cb72e-4f0d-45c7-833f-b31ffe95f8fb수.jpeg"
        ]
    }
}
```

4. GetLogPlay (로그 재생 조회)

- 기본 정보

|method|URL|
|---|------|
|GET|http://musiclog.site/api/log/{logId}/play|

- 요청

**Header**

|name|description|required|
|----|--------|---|
|Authorization|Authorization: Bearer ${Access_Token}<br>인증 토큰|O|

**PathVariable**

|name|type|description|required|
|----|----|--------|---|
|logId|long|로그 번호|O|

- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|status|int|상태 코드|O|
|message|String|상태 메시지|O|
|data|Object|응답 데이터|O|

**data**

|name|type|description|required|
|----|----|--------|---|
|title|String|영상 제목|O|
|channelTitle|String|유튜브 채널 이름|O|
|publishedAt|String|유튜브 영상 게시일|O|
|youtubeId|String|유튜브 영상 id|O|


- Sample

**Request**
```shell
curl -v -X GET "http://musiclog.site/api/log/{logId}/play" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" 
```


**Response**

```json
HTTP/1.1 200 OK
{
    "status": 200,
    "message": "로그(PLAY 정보) 조회 완료",
    "data": {
        "title": "정국 (Jung Kook) &#39;3D (feat. Jack Harlow)&#39; Official Teaser",
        "channelTitle": "HYBE LABELS",
        "publishedAt": "2023-09-27T04:00:01Z",
        "youtubeId": "jb_gyd9c9gk"
    }
}
```

5. GetFullLog (로그 전체 조회)

- 기본 정보

|method|URL|
|---|------|
|GET|http://musiclog.site/api/log/{logId}|

- 요청

**Header**

|name|description|required|
|----|--------|---|
|Authorization|Authorization: Bearer ${Access_Token}<br>인증 토큰|O|

**PathVariable**

|name|type|description|required|
|----|----|--------|---|
|logId|long|로그 번호|O|

- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|status|int|상태 코드|O|
|message|String|상태 메시지|O|
|data|Object|응답 데이터|O|

**data**

|name|type|description|required|
|----|----|--------|---|
|musicResponseDto|Object|로그 음악 dto|O|
|recordResponseDto|Object|로그 레코드 dto|O|
|playResponseDto|Object|로그 재생 dto|O|


**musicResponseDto**

|name|type|description|required|
|----|----|--------|---|
|albumImageUrl|String|앨범 이미지 url|O|
|artists|List<String>|아티스트명|O|
|name|String|노래 제목|O|
|review|String|리뷰|O|
|feeling|String|감정|O|
|time|String|시간|O|
|weather|String|날씨|O|
|location|String|위치|O|
|date|LocalDate|로그 작성 날짜|O|

**recordResponseDto**

|name|type|description|required|
|----|----|--------|---|
|record|String|기록|O|
|fileUrls|List<String>|이미지 파일 url|O|

**playResponseDto**

|name|type|description|required|
|----|----|--------|---|
|title|String|영상 제목|O|
|channelTitle|String|유튜브 채널 이름|O|
|publishedAt|String|유튜브 영상 게시일|O|
|youtubeId|String|유튜브 영상 id|O|

- Sample

**Request**
```shell
curl -v -X GET "http://musiclog.site/api/log/{logId}" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" 
```


**Response**

```json
HTTP/1.1 200 OK
{
    "status": 200,
    "message": "로그 전체 정보 조회 완료",
    "data": {
        "musicResponseDto": {
            "albumImageUrl": "https://i.scdn.co/image/ab67616d0000b2736ca5c90113b30c3c43ffb8f4",
            "artists": [
                "Eminem",
                "Dina Rae"
            ],
            "name": "Superman",
            "review": null,
            "feeling": "EXCITEMENT",
            "time": "MORNING",
            "weather": "SUNNY",
            "location": null,
            "date": "2023-08-22"
            },
        "recordResponseDto": {
            "record": null,
            "fileUrls": [
                "https://s3.ap-northeast-2.amazonaws.com/music-log-bucket/images/e557a71d-12b9-49eb-8482-9fd641ecdf23수달.jpeg",
                "https://s3.ap-northeast-2.amazonaws.com/music-log-bucket/images/0bdfb4ef-7e29-48bf-8e5c-fef795788c70달.jpeg"
            ]
        },
        "playResponseDto": {
            "title": "정국 (Jung Kook) &#39;3D (feat. Jack Harlow)&#39; Official Teaser",
            "channelTitle": "HYBE LABELS",
            "publishedAt": "2023-09-27T04:00:01Z",
            "youtubeId": "jb_gyd9c9gk"
        }
    }
}
```

6. DeleteLog (로그 삭제)

- 기본 정보

|method|URL|
|---|------|
|DELETE|http://musiclog.site/api/log/{logId}|

- 요청

**Header**

|name|description|required|
|----|--------|---|
|Authorization|Authorization: Bearer ${Access_Token}<br>인증 토큰|O|

**PathVariable**

|name|type|description|required|
|----|----|--------|---|
|logId|long|로그 번호|O|

- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|status|int|상태 코드|O|
|message|String|상태 메시지|O|

- Sample

**Request**
```shell
curl -v -X DELETE "http://musiclog.site/api/log/{logId}" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" 
```


**Response**

```json
HTTP/1.1 200 OK
{
    "status": 200,
    "message": "로그 삭제 완료"
}
```

7. UpdateLog (로그 수정)

- 기본 정보

|method|URL|
|---|------|
|PUT|http://musiclog.site/api/log/{logId}|

- 요청

**Header**

|name|description|required|
|----|--------|---|
|Authorization|Authorization: Bearer ${Access_Token}<br>인증 토큰|O|
|Content-Type|multipart/form-data|O|

**PathVariable**

|name|type|description|required|
|----|----|--------|---|
|logId|long|로그 번호|O|


**Body**

|name|type|description|required|
|----|--------|---|---|
|images|Object|이미지|O|
|saveLogRequestDto|Object|로그 저장 dto|O|

**images**
|name|type|description|required|
|----|--------|---|---|
|images|Object|파일 이름|O|

**saveLogRequestDto**
|name|type|description|required|
|----|--------|---|---|
|spotifyId|String|스포티 파이 id(스포티파이 음악일 때)|X|
|location|String|위치|X|
|record|String|기록|X|
|review|String|리뷰|X|
|videoId|String|유튜브 영상 id|X|
|title|String|유튜브 영상 제목|X|
|channelTitle|String|유튜브 채널 이름|X|
|publishedAt|String|유튜브 영상 게시일|X|
|data|LocalDate|날짜|O|
|temp|boolean|임시저장 여부(false이면 완전저장, true이면 임시저장)|O|
|feeling|String|감정|O|
|time|String|시간|O|
|weather|String|날씨|O|
|season|String|계절|O|
|name|String|노래 제목(커스텀 음악일 때)|X|
|imageUrl|String|커스텀 음악 이미지 url(커스텀 음악일 때)|X| 
|artist|String|아티스트(커스텀 음악일 때)|X| 
|MusicType|String|음악 타입|O|


- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|status|int|상태 코드|O|
|message|String|상태 메시지|O|
|data|Object|응답 데이터|O|

**data**

|name|type|description|required|
|----|----|--------|---|
|logId|long|로그 번호|O|

- Sample

**Request**
ex) 커스텀 음악
```shell
curl -v -X POST "http://musiclog.site/api/log" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -F 'saveLogRequestDto={
    "spotifyId": null,
    "location": null,
    "record": null,
    "review": null,
    "videoId": null,
    "title": null,
    "channelTitle": null,
    "publishedAt": null,
    "date": "2023-08-22",
    "temp": true,
    "feeling": "EXCITEMENT",
    "time": "MORNING",
    "weather": "SUNNY",
    "season": "SPRING",
    "name": "김",
    "artist": "김",
    "imageUrl": "images/asdf",
    "musicType": "CUSTOM"
}' \
  -F 'images=수달.jpeg' \
  -F 'images=수.jpeg'
```

ex) 스포티파이 음악
```shell
curl -v -X POST "http://musiclog.site/api/log" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -F 'saveLogRequestDto={
    "spotifyId": "5sdQOyqq2IDhvmx2lHOpwd",
    "location": null,
    "record": null,
    "review": null,
    "videoId": null,
    "title": null,
    "channelTitle": null,
    "publishedAt": null,
    "date": "2023-08-22",
    "temp": false,
    "feeling": "EXCITEMENT",
    "time": "MORNING",
    "weather": "SUNNY",
    "season": "SPRING",
    "name": null,
    "artist": null,
    "imageUrl": null,
    "musicType": "SPOTIFY"
}' \
  -F 'images=수달.jpeg' \
  -F 'images=수.jpeg'
```


**Response**

```json
HTTP/1.1 200 OK
{
    "status": 200,
    "message": "로그 수정 완료"
}
```

8. GetTempLogs (임시저장 로그 정보 조회)

- 기본 정보

|method|URL|
|---|------|
|GET|http://musiclog.site/api/log/temp

- 요청

**Header**

|name|description|required|
|----|--------|---|
|Authorization|Authorization: Bearer ${Access_Token}<br>인증 토큰|O|

- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|status|int|상태 코드|O|
|message|String|상태 메시지|O|
|data|Object|응답 데이터|O|

**data**

|name|type|description|required|
|----|----|--------|---|
|TempLogMusicInfoList|List<TempLogMusicInfo>|임시저장 로그 정보|O|

**TempLogMusicInfoList**

|name|type|description|required|
|----|----|--------|---|
|logId|long|로그 번호|O|
|albumImageUrl|String|앨범이미지 url|O|
|name|String|노래 제목|O|
|artists|List<String>|아티스트 명|O|


- Sample

**Request**
```shell
curl -v -X GET "http://musiclog.site/api/log/temp" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" 
```


**Response**

```json
HTTP/1.1 200 OK
{
    "status": 200,
    "message": "임시저장 로그 정보 조회 완료",
    "data": {
        "TempLogMusicInfoList": [
            {
                "logId": 7,
                "albumImageUrl": "https://i.scdn.co/image/ab67616d0000b2736ca5c90113b30c3c43ffb8f4",
                "name": "Superman",
                "artists": [
                    "Eminem",
                    "Dina Rae"
                ]
            },
            {
                "logId": 5,
                "albumImageUrl": "images/asdf.jpg",
                "name": "봄날",
                "artists": [
                    "bts"
                ]
            },
            ////...
        ]
    }
}
```

9. GetMonthCalenderInfo (월별 캘린더 로그 정보 조회)

- 기본 정보

|method|URL|
|---|------|
|GET|http://musiclog.site/api/log/calender/month/{date}

- 요청

**Header**

|name|description|required|
|----|--------|---|
|Authorization|Authorization: Bearer ${Access_Token}<br>인증 토큰|O|

**PathVariable**

|name|type|description|required|
|----|----|--------|---|
|date|String|기록 날짜|O|

- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|status|int|상태 코드|O|
|message|String|상태 메시지|O|
|data|Object|응답 데이터|O|

**data**

|name|type|description|required|
|----|----|--------|---|
|lastMonthLogInfo|Object|이전 달 로그 정보|O|
|thisMonthLogInfo|Object|이번 달 로그 정보|O|
|nextMonthLogInfo|Object|다음 달 로그 정보|O|


**lastMonthLogInfo**

|name|type|description|required|
|----|----|--------|---|
|year|int|연도|O|
|month|int|달|O|
|dayCount|long|기록한 날짜 수|O|
|recordCount|long|총 기록 개수|O|
|calenderAlbumImageInfoList|List<Object>|앨범 이미지 정보 리스트|O|

**thisMonthLogInfo**

|name|type|description|required|
|----|----|--------|---|
|year|int|연도|O|
|month|int|달|O|
|dayCount|long|기록한 날짜 수|O|
|recordCount|long|총 기록 개수|O|
|calenderAlbumImageInfoList|List<Object>|앨범 이미지 정보 리스트|O|

**nextMonthLogInfo**

|name|type|description|required|
|----|----|--------|---|
|year|int|연도|O|
|month|int|달|O|
|dayCount|long|기록한 날짜 수|O|
|recordCount|long|총 기록 개수|O|
|calenderAlbumImageInfoList|List<Object>|앨범 이미지 정보 리스트|O|

**calenderAlbumImageInfoList**

|name|type|description|required|
|----|----|--------|---|
|date|LocalDate|기록 날짜|O|
|albumImageUrl|String|앨범 이미지 url|O|


- Sample

**Request**
```shell
curl -v -X GET "http://musiclog.site/api/log/calender/month/2023-10-22" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" 
```


**Response**

```json
HTTP/1.1 200 OK
{
    "status": 200,
    "message": "월별 캘린더 로그 정보 조회 완료",
    "data": {
        "lastMonthLogInfo": {
            "year": 2023,
            "month": 9,
            "dayCount": 0,
            "recordCount": 0,
            "calenderAlbumImageInfoList": []
        },
        "thisMonthLogInfo": {
            "year": 2023,
            "month": 10,
            "dayCount": 4,
            "recordCount": 10,
            "calenderAlbumImageInfoList": [
                {
                    "date": "2023-10-22",
                    "albumImageUrl": "images/asdf"
                },
                {
                    "date": "2023-10-23",
                    "albumImageUrl": "images/asdf"
                },
                {
                    "date": "2023-10-24",
                    "albumImageUrl": "images/asdf"
                },
                {
                    "date": "2023-10-25",
                    "albumImageUrl": "images/asdf"
                }
            ]
        },
        "nextMonthLogInfo": {
            "year": 2023,
            "month": 11,
            "dayCount": 0,
            "recordCount": 0,
            "calenderAlbumImageInfoList": []
        }
    }
}
```

10. GetDayCalenderInfo (일별 캘린더 로그 정보 조회)

- 기본 정보

|method|URL|
|---|------|
|GET|http://musiclog.site/api/log/calender/day/{date}

- 요청

**Header**

|name|description|required|
|----|--------|---|
|Authorization|Authorization: Bearer ${Access_Token}<br>인증 토큰|O|

**PathVariable**

|name|type|description|required|
|----|----|--------|---|
|date|String|기록 날짜|O|

- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|status|int|상태 코드|O|
|message|String|상태 메시지|O|
|data|List<Object>|응답 데이터|O|

**data**

|name|type|description|required|
|----|----|--------|---|
|logId|long|로그 id|O|
|albumImageUrl|String|앨범 이미지 url|O|
|artists|List<String>|아티스트 리스트|O|
|name|String|노래 제목|O|
|representation|boolean|대표이미지 여부|O|


- Sample

**Request**
```shell
curl -v -X GET "http://musiclog.site/api/log/calender/day/2023-10-22" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" 
```


**Response**

```json
HTTP/1.1 200 OK
{
    "status": 200,
    "message": "일별 캘린더 로그 정보 조회 완료",
    "data": [
        {
            "logId": 11,
            "albumImageUrl": "images/asdfasdf.jpg",
            "artists": [
                "뉴진스"
            ],
            "name": "Hype boy",
            "representation": true
        },
        {
            "logId": 12,
            "albumImageUrl": "images/asdfasdfw.png",
            "artists": [
                "뉴진스"
            ],
            "name": "Ditto",
            "representation": false
        },
        {
            .../
        }
    ]
}
```

11. UpdateRepresentationImage (대표이미지 설정 및 변경)

- 기본 정보

|method|URL|
|---|------|
|PUT|http://musiclog.site/api/log/calender/day/{date}/{logId}

- 요청

**Header**

|name|description|required|
|----|--------|---|
|Authorization|Authorization: Bearer ${Access_Token}<br>인증 토큰|O|

**PathVariable**

|name|type|description|required|
|----|----|--------|---|
|date|String|기록 날짜|O|
|logId|long|로그 번호|O|


- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|status|int|상태 코드|O|
|message|String|상태 메시지|O|
|data|List<Object>|응답 데이터|O|

**data**

|name|type|description|required|
|----|----|--------|---|
|logId|long|로그 id|O|
|albumImageUrl|String|앨범 이미지 url|O|
|artists|List<String>|아티스트 리스트|O|
|name|String|노래 제목|O|
|representation|boolean|대표이미지 여부|O|


- Sample

**Request**
```shell
curl -v -X GET "http://musiclog.site/api/log/calender/day/2023-10-22/12" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" 
```


**Response**

```json
HTTP/1.1 200 OK
{
    "status": 200,
    "message": "대표 이미지 설정 및 변경 완료",
    "data": [
        {
            "logId": 12,
            "albumImageUrl": "images/asdfasdf.jpg",
            "artists": [
                "뉴진스"
            ],
            "name": "Hype boy",
            "representation": true
        },
        {
            "logId": 11,
            "albumImageUrl": "images/asdfasdfw.png",
            "artists": [
                "뉴진스"
            ],
            "name": "Ditto",
            "representation": false
        },
        {
            .../
        }
    ]
}
```

12. GetPopulatedCategories (마이플레이리스트 카테고리 활성화 여부 조회)

- 기본 정보

|method|URL|
|---|------|
|PUT|http://musiclog.site/api/log/myplaylist

- 요청

**Header**

|name|description|required|
|----|--------|---|
|Authorization|Authorization: Bearer ${Access_Token}<br>인증 토큰|O|

- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|status|int|상태 코드|O|
|message|String|상태 메시지|O|
|data|List<Object>|응답 데이터|O|

**data**

|name|type|description|required|
|----|----|--------|---|
|feelingStatus|Object|감정 활성화 여부|O|
|timeStatus|Object|시간 활성화 여부|O|
|weatherStatus|Object|날씨 활성화 여부|O|
|seasonStatus|Object|계절 활성화 여부|O|

**feelingStatus**

|name|type|description|required|
|----|----|--------|---|
|HAPPINESS|boolean|행복|O|
|EXCITEMENT|boolean|신남|O|
|FLUTTER|boolean|설렘|O|
|SERENITY|boolean|평온|O|
|EMPTINESS|boolean|공허|O|
|DEPRESSION|boolean|우울|O|
|SADNESS|boolean|슬픔|O|
|ANGER|boolean|분노|O|

**timeStatus**

|name|type|description|required|
|----|----|--------|---|
|MORNING|boolean|아침|O|
|LUNCH|boolean|점심|O|
|DINNER|boolean|저녁|O|
|DAWN|boolean|새벽|O|

**weatherStatus**

|name|type|description|required|
|----|----|--------|---|
|SUNNY|boolean|맑음|O|
|CLOUDY|boolean|흐림|O|
|RAIN|boolean|비|O|
|SNOW|boolean|눈|O|

**seasonStatus**

|name|type|description|required|
|----|----|--------|---|
|SPRING|boolean|봄|O|
|SUMMER|boolean|여름|O|
|AUTUMN|boolean|가을|O|
|WINTER|boolean|겨울|O|

- Sample

**Request**
```shell
curl -v -X GET "http://musiclog.site/api/log/myplaylist" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" 
```


**Response**

```json
HTTP/1.1 200 OK
{
    "status": 200,
    "message": "필터 활성화 여부 조회 완료",
    "data": {
        "feelingStatus": {
            "happiness": false,
            "excitement": true,
            "serenity": false,
            "emptiness": false,
            "depression": false,
            "flutter": false,
            "sadness": false,
            "anger": false
        },
        "timeStatus": {
            "morning": true,
            "lunch": false,
            "dinner": false,
            "dawn": false
        },
        "weatherStatus": {
            "sunny": true,
            "cloudy": false,
            "rain": false,
            "snow": false
        },
        "seasonStatus": {
            "spring": true,
            "summer": false,
            "autumn": false,
            "winter": false
        }
    }
}
```

13. GetRecordCountByFilter (마이플레이리스트 필터별 기록 개수 조회)

- 기본 정보

|method|URL|
|---|------|
|PUT|http://musiclog.site/api/log/myplaylist/filter

- 요청

**Header**

|name|description|required|
|----|--------|---|
|Authorization|Authorization: Bearer ${Access_Token}<br>인증 토큰|O|

**Params**

|name|description|required|
|----|--------|---|
|feeling|기분|X|
|time|시간|X|
|weather|날씨|X|
|season|계절|X|


- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|status|int|상태 코드|O|
|message|String|상태 메시지|O|
|data|Long|기록 개수|O|


- Sample

**Request**
```shell
curl -v -X GET "http://musiclog.site/api/log/myplaylist/filter?feeling=EXCITEMENT&time=MORNING&weather=SUNNY&season=SPRING" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" 
```


**Response**

```json
HTTP/1.1 200 OK
{
    "status": 200,
    "message": "필터별 기록 개수 조회 완료",
    "data": 12
}
```

14. GetMyPlaylistByFilter (마이플레이리스트 필터 결과 조회)

- 기본 정보

|method|URL|
|---|------|
|PUT|http://musiclog.site/api/log/myplaylist/filter/result

- 요청

**Header**

|name|description|required|
|----|--------|---|
|Authorization|Authorization: Bearer ${Access_Token}<br>인증 토큰|O|

**Params**

|name|description|required|
|----|--------|---|
|feeling|기분|X|
|time|시간|X|
|weather|날씨|X|
|season|계절|X|


- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|status|int|상태 코드|O|
|message|String|상태 메시지|O|
|data|Object|응답 데이터|O|

**data**

|name|type|description|required|
|----|----|--------|---|
|feelingColor|String|기분 상태 색상|O|
|timeColor|String|시간 상태 색상|O|
|weatherColor|String|날씨 상태 색상|O|
|seasonColor|String|계절 상태 색상|O|
|dateRangeText|String|날짜 범위 텍스트|O|
|filterText|String|필터 텍스트|O|
|randomMyPlaylistDtoList|List<Object>|랜덤 플레이리스트 결과 dto 리스트|O|

**randomMyPlaylistDtoList**

|name|type|description|required|
|----|----|--------|---|
|albumImageUrl|String|앨범 이미지 url|O|
|artists|List<String>|아티스트 리스트|O|
|name|String|노래 제목|O|


- Sample

**Request**
```shell
curl -v -X GET "http://musiclog.site/api/log/myplaylist/filter?feeling=EXCITEMENT&time=MORNING&weather=SUNNY&season=SPRING" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" 
```


**Response**

```json
HTTP/1.1 200 OK
{
    "status": 200,
    "message": "마이플레이리스트 필터 결과 조회 완료",
    "data": {
        "feelingColor": "7744E4",
        "timeColor": "E9FFAC",
        "weatherColor": null,
        "seasonColor": "BDFF89",
        "dateRangeText": "2023.10.22 - 2023.10.25",
        "filterText": "신나고 맑은 봄 아침에 기록한 음악",
        "randomMyPlaylistDtoList": [
            {
                "albumImageUrl": "https://i.scdn.co/image/ab67616d0000b2733d98a0ae7c78a3a9babaf8af",
                "artists": [
                    "NewJeans"
                ],
                "name": "Super Shy"
            },
            {
                "albumImageUrl": "https://i.scdn.co/image/ab67616d0000b2733d98a0ae7c78a3a9babaf8af",
                "artists": [
                    "NewJeans"
                ],
                "name": "Ditto"
            },
            {
                "albumImageUrl": "images/asdf",
                "artists": [
                    "김"
                ],
                "name": "김"
            },
            {
                "albumImageUrl": "images/asdf",
                "artists": [
                    "김"
                ],
                "name": "김"
            },
            {
                "albumImageUrl": "images/asdf",
                "artists": [
                    "김"
                ],
                "name": "김"
            }
        ]
    }
}
```

---

### Music

1. Spotify-SearchMusic (Spotify 음악 검색)

- 기본 정보

|method|URL|
|---|------|
|GET|/api/music/spotify|

- 요청

**Header**

|name|description|required|
|----|--------|---|
|Authorization|Authorization: Bearer ${Access_Token}<br>인증 토큰|O|

**Params**

|name|description|required|
|----|--------|---|
|query|검색어|X|
|offset|페이지(default = 0)|X|


- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|tracks|track[]|검색된 음악 정보|O|

**track**

|name|type|description|required|
|----|----|--------|---|
|offset|Integer|현재 페이지|O|
|total|Integer|반환된 항목 개수|O|
|items|item[]|트랙 정보|O|

**item**

|name|type|description|required|
|----|----|--------|---|
|id|String|spotify 고유 ID 값|O|
|name|String|트랙 이름|O|
|album|album|앨범 정보|O|
|artists|artist[]|아티스트 정보|O|

**album**

|name|type|description|required|
|----|----|--------|---|
|id|String|spotify 고유 ID 값|O|
|name|String|앨범 이름|O|
|totalTracks|Integer|앨범에 속한 트랙 개수|O|
|releaseDate|String|해당 앨범의 출시 날짜|O|
|releaseDatePrecision|String|출시 날짜 표기 방식(`year`, `month`, `day`)|O|
|images|image[]|이미지 정보|X|

**artist**

|name|type|description|required|
|----|----|--------|---|
|id|String|spotify 고유 ID 값|O|
|name|String|아티스트 이름|O|
|images|image[]|이미지 정보|X|

**image**

|name|type|description|required|
|----|----|--------|---|
|url|String|이미지 리소스 url|O|
|height|Integer|세로 크기|O|
|width|Integer|가로 크기|O|


- Sample

**Request**

```shell
curl -v -X GET "https://host/api/music/spotify?query=supershy&offset=1"\n
    -H "Authorization: Bearer ${ACCESS_TOKEN}"
```

**Response**

```json
HTTP/1.1 200 OK
{
    "tracks": {
        "offset": 1,
        "total": 10,
        "items": [
            {
                "id": "track01",
                "name": "SuperShy",
                "album": {
                    "id": "album01",
                    "name": "SuperShy",
                    "totalTracks": 6,
                    "releaseDate": "2023-07",
                    "releaseDatePrecision": "MONTH",
                    "images": [
                        {
                            "url": "https://host/image01",
                            "width": 500,
                            "height": 500
                        }
                    ]
                },
                "artists": [
                    {
                        "id": "artist01",
                        "name": "NewJeans",
                        "images": [],
                    }
                ]
            },
            {
                //...
            }
        ]
    }
}
```

2. Custom-SearchMusic (Custom 음악 리스트 검색)

- 기본 정보

|method|URL|
|---|------|
|GET|/api/music/custom|

- 요청

**Header**

|name|description|required|
|----|--------|---|
|Authorization|Authorization: Bearer ${Access_Token}<br>인증 토큰|O|

**Params**

|name|description|required|
|----|--------|---|
|query|검색어|O|
|offset|페이지(default = 0)|X|
|size|결과 최대 개수(default = 10)|X|


- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|offset|Integer|현재 페이지|O|
|total|Integer|반환된 항목 개수|O|
|items|item[]|트랙 정보|O|

**item**

|name|type|description|required|
|----|----|--------|---|
|id|String|고유 ID 값|O|
|name|String|트랙 이름|O|
|artist|String|아티스트 이름|O|
|imageUrl|String|이미지 경로|O|


- Sample

**Request**

```shell
curl -v -X GET "https://host/api/music/custom?query=supershy&offset=0"\n
    -H "Authorization: Bearer ${ACCESS_TOKEN}"
```

**Response**

```json
HTTP/1.1 200 OK
{
    "tracks": {
        "offset": 0,
        "total": 2,
        "items": [
            {
	            "id": 1,
	            "name": "SuperShy",
	            "artist": "newjeans",
	            "imageUrl": "https://..."
            },
            {
                "id": 2,
	            "name": "SuperSuperShy",
	            "artist": "oldjeans",
	            "imageUrl": "https://..."
            }
        ]
    }
}
```

3. Custom-SearchMusic (Custom 음악 단일 검색)

- 기본 정보

|method|URL|
|---|------|
|GET|/api/music/custom/{customMusicId}|

- 요청

**Header**

|name|description|required|
|----|--------|---|
|Authorization|Authorization: Bearer ${Access_Token}<br>인증 토큰|O|

**PathVariable**

|name|description|required|
|----|--------|---|
|customMusicId|CustomMusic 고유 ID 값|O|


- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|id|String|고유 ID 값|O|
|name|String|트랙 이름|O|
|artist|String|아티스트 이름|O|
|imageUrl|String|이미지 경로|O|

- Sample

**Request**

```shell
curl -v -X GET "https://host/api/music/custom/1"\n
    -H "Authorization: Bearer ${ACCESS_TOKEN}"
```

**Response**

```json
HTTP/1.1 200 OK
{
	"id": 1,
	"name": "SuperShy",
	"artist": "newjeans",
	"imageUrl": "https://..."
}
```


---

### Image

1. ImageDelete (단일 이미지 삭제)
- 기본 정보

|method|URL|
|---|------|
|DELETE|http://musiclog.site/api/log/image|

- 요청

**Header**

|name|description|required|
|----|--------|---|
|Authorization|Authorization: Bearer ${Access_Token}<br>인증 토큰|O|

**Params**

|name|description|required|
|----|--------|---|
|fileName|파일 이름|O|


- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|status|int|상태 코드|O|
|message|String|상태 메시지|O|


- Sample

**Request**

```shell
curl -v -X DELETE "http://musiclog.site/api/log/image?fileName=images/4be012f3-d4c7-480c-bea7-f7803e051368수달.jpeg"\n
    -H "Authorization: Bearer ${ACCESS_TOKEN}"
```

**Response**
```json
HTTP/1.1 200 OK
{
    "status": 200,
    "message": "이미지 삭제 완료",
}
```

**Response**
```json
HTTP/1.1 400 Bad Request - 이미지 삭제 실패
{
    "status": 400,
    "message": "찾을 수 없는 리소스입니다.",
}
```

---

### Youtube

1. SearchYoutubeVideos (유튜브 영상 검색)

- 기본 정보

|method|URL|
|---|------|
|GET|http://musiclog.site/api/youtube/video|

- 요청

**Header**

|name|description|required|
|----|--------|---|
|Authorization|Authorization: Bearer ${Access_Token}<br>인증 토큰|O|

**Params**

|name|description|required|
|----|--------|---|
|query|검색어|O|
|pageToken|페이지 토큰(nextPageToken or prevPageToken)|X|


- 응답

**Body**

|name|type|description|required|
|----|----|--------|---|
|status|int|상태 코드|O|
|message|String|상태 메시지|O|
|data|Object|응답 데이터|O|

**data**

|name|type|description|required|
|----|----|--------|---|
|nextPageToken|String|다음 페이지 토큰|X|
|prevPageToken|String|이전 페이지 토큰|X|
|items|item[]|영상 정보|O|

**item**

|name|type|description|required|
|----|----|--------|---|
|id|Object|유튜브 영상 ID 정보|O|
|snippet|Object|유튜브 영상 정보|O|

**id**

|name|type|description|required|
|----|----|--------|---|
|videoId|String|유튜브 영상 고유 ID 값|O|


**snippet**

|name|type|description|required|
|----|----|--------|---|
|publishedAt|String|유튜브 영상 게시일|O|
|title|String|유튜브 영상 제목|O|
|channelTitle|String|영상 채널 이름|X|


- Sample

**Request**

```shell
curl -v -X GET "http://musiclog.site/api/youtube/video?query=bts&pageToken=CBkQAA"\n
    -H "Authorization: Bearer ${ACCESS_TOKEN}"
```

**Response**
```json
HTTP/1.1 200 OK
{
    "status": 200,
    "message": "유튜브 영상 조회 완료",
    "data": {
        "nextPageToken": "CDIQAA",
        "prevPageToken": "CBkQAQ",
        "items": [
            {
                "id": {
                    "videoId": "yTsINmrAK4I"
                },
                "snippet": {
                    "publishedAt": "2023-08-11T04:00:02Z",
                    "title": "V &#39;Rainy Days&#39; Official MV",
                    "channelTitle": "HYBE LABELS"
                }
            },
            {
                //...
            }
        ]
    }
}
```
