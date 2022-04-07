### **Server URL: `http://<Server IP>:<Port>`**

## Example Code

>🔗 아래 예제 코드는 [axios](https://github.com/axios/axios#example) 모듈을 사용하여 작성되었습니다.

```js
async function getDataFromServer(url, body) {
  try {
    const { data } = await axios.get(encodeURI(url)); // GET Request
    // const { data } = await axios.post(encodeURI(url), body); // POST Request
    return data;
  } catch ({ response: { status, statusText } }) {
    console.error(`${status} ${statusText}`);
  }
}

getDataFromServer(`${url}${endpoint}`, {
  // ... body
})
  .then((data) => {
    // ... do stuff
  })
  .catch((error) => {
    // ... handle error
  });
```

## Tag

### GET

<details>
<summary>Request</summary>
<p>

`GET /tags?tag_name=<tag_name>`  

`<tag_name>`을 소유한 company의 목록을 요청한다. 

</p>
</details>

<details>
<summary>Response</summary>
<p>

```yaml
[
  {
    "id": 1,
    "company": "Apple"
  },
  {
    "id": 2,
    "company": "Samsung"
  },
  {
    "id": 3,
    "company": "LG"
  }
]
```

</p>
</details>

---

## Company

### GET

<details>
<summary>Request</summary>
<p>

`GET /company/<company_id>`

<company_id>에 해당하는 company의 department 목록을 요청한다.

</p>
</details>

<details>
<summary>Response</summary>
<p>

```yaml
{
  "company": "Apple",
  "departments": [
    {
      "id": 1,
      "department": "service"
    },
    {
      "id": 2,
      "department": "reaper"
    },
  ]
}
```

</p>
</details>

---

## Department

### GET

<details>
<summary>Request</summary>
<p>

`GET /department/<department_id>`

<department_id>에 해당하는 department의 정보를 요청한다.

</p>
</details>

<details>
<summary>Response</summary>
<p>

```yaml
{
  "id": 1,
  "department": "서비스지원부서",
  "CS_numbers": [
    {
       "number": "02-123-1234",
       "guides": [
        {
         "description": "퀵 가이드 설명입니다."
        }
      ]
    }
  ],
  "services": [
    {
      "service": "A/S"
    }
  ]
}
```

</p>
</details>

---

## User

### GET

<details>
<summary>Request</summary>
<p>

`GET /user`

현재 sign in 중인 사용자의 정보를 요청한다.

</p>
</details>

<details>
<summary>Response</summary>
<p>

```yaml
{
  "id": 1,
  "username": "modoo",
  "email": "modoo-cs@gmail.com"
}
```

</p>
</details>

### POST

<details>
<summary>Request</summary>
<p>

`POST /user`

```yaml
{
  "username": "kimcoding"
}
```

```yaml
{
  "email": "kimcoding@gmail.com"
}
```

```yaml
{
  "password": "password"
}
```

현재 sign in 중인 사용자의 정보를 변경한다.

</p>
</details>

<details>
<summary>Response</summary>
<p>

```yaml
{
   "id": 1
}
```

- 이미 존재하는 email로 변경하려는 경우 `409` status code 응답

</p>
</details>

---

## User / Sign in

### POST

<details>
<summary>Request</summary>
<p>

`POST /user/sign-in`

```yaml
{
  "email": "kimcoding@gmail.com",
  "password": "password"
}
```

입력한 정보를 기반으로 sign in을 요청한다.

</p>
</details>

<details>
<summary>Response</summary>
<p>

#### Response

```yaml
{
  "id": 1
}
```

- sign in 실패 시 `404` status code 반환

</p>
</details>

## User / Sign up

### POST

<details>
<summary>Request</summary>
<p>

`POST /user/sign-up`

```yaml
{
  "email": "kimcoding@gmail.com",
  "password": "password"
}
```

입력한 정보를 기반으로 sign up을 요청한다.

</p>
</details>

<details>
<summary>Response</summary>
<p>

```yaml
{
  "id": 1
}
```

- 이미 존재하는 email의 경우 `409` status code 응답
- 유효성 검사는 client에서 처리 필요

</p>
</details>

## User / Sign Out

### GET

<details>
<summary>Request</summary>
<p>

`GET /user/sign-out`

sign out을 요청한다.

</p>
</details>

<details>
<summary>Response</summary>
<p>

```yaml
{
  "id": 1
}
```

</p>
</details>

---

## Wallet

### GET

<details>
<summary>Request</summary>
<p>

`GET /wallet`  
`GET /wallet/<department_id>`

현재 사용자와 연결된 company-department 정보를 담은 배열을 요청한다. `<department_id>`가 추가된다면 해당 department가 포함되었는지 여부를 확인한다.

</p>
</details>

<details>
<summary>Response</summary>
<p>

`GET /wallet`

```yaml
[
  {
    "id": 1,
    "company": "Apple",
    "departments": [
      {
        "id": 1,
        "department": "service 지원 부서"
      },
      {
        "id": 4,
        "department": "교환/환불 부서"
      }
    ]
  },
  {
    "id": 4,
    "company": "LG",
    "departments": [
      {
        "id": 2,
        "department": "A/S 지원 부서"
      }
    ]
  }
]
```

`GET /wallet/2`

```yaml
{
  "include": true,
}
```

- 현재 로그인 중인 사용자가 없다면 `404` error code를 응답한다.

</p>
</details>

### POST

<details>
<summary>Request</summary>
<p>

`POST /wallet`

추가하고자 하는 department의 id를 보낸다.

```yaml
{
  "id": 1
}
```

현재 사용자의 wallet에 company-department를 추가한다. 성공적으로 추가하면, 추가된 `company_id`와 `department_id`를 json 형태의 data로 응답한다.

</p>
</details>

<details>
<summary>Response</summary>
<p>

```yaml
{
  "company_id": 1,
  "department_id": 1
}
```

- 현재 로그인 중인 사용자가 없다면 `404` error code를 응답한다.
- 이미 생성된 wallet일 경우 `409` error code를 응답한다.

</p>
</details>


