# API DOCS

**Description**
Music Log API Docs

## INDEX

- [template](#template)
- [Auth](#auth)
- [Log](#log)
- [Music](#music)
  - SearchMusic (음악 검색)
- [Image](#image)
- [Youtube](#youtube)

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
```text
HTTP/1.1 200 OK
{
    "id": 1,
    "expires_in": 3600
}
```

---

### Auth


---


### Log


---

### Music

1. SearchMusic (음악 검색)

---

### Image


---

### Youtube