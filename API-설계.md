# API 명세서

## User

### 유저정보 받아오기
 `GET /user/:user_id`

#### response body
```
{
    id : int,
    name: string,
    img: string
}
```
### 찜 목록 받아오기
 `GET /user/:user_id/wishlist`

#### response body
```
[
    {
        post_id: number,
        category_id: number,
        title: string,
        capacity: number,
        deadline: string
    }
]
```
### 상품 찜하기
 `POST /user/:user_id/wishlist`

#### request parameter
```
{
    post_id : int
}
```
#### response body
```
Status: 201 Created
```

### 상품을 유저가 찜했는지 확인하기
 `GET /user/:post_id`

#### response body
```
{
    is_wish: boolean
}
```

## Post

### 게시글 리스트 받아오기
 `GET /post`

#### request parameter
```
{
    offset: number,
    limit: number,
    search: string,
    category: number,
    finished: boolean,
    lat: number,
    long: number
}
```
#### response body
```
[
    {
        id: number,
        category_id: number,
        title: string,
        capacity: number,
        deadline: string
    },
    ...
]
```

### 게시글 상세정보 받아오기
 `GET /post/:post_id`

#### request parameter
```
{}
```
#### response body
```
{
    id: number,
    host: number,
    host_name: string,
    host_img: string,
    category_name: string,
    title: string,
    content: string,
    capacity: number,
    deadline: string,
    finished: boolean,
    lat: number,
    long: number.
    created_at: string,
    participant_count: number,
    url : [
        string,,,
    ],
}
```

### 게시글 작성
 `POST /post`

#### request parameter
```
{
    host: number,
    category_id: number,
    title: string,
    content: string,
    capacity: number,
    deadline: string,
    lat: number,
    long: number,
    url: [
        string, ...
    ]
}
```
#### response body
```
Status: 201 Created
```


## Chat

### 게시글에 대한 채팅 받아오기
 `GET /chat/:post_id`

#### response body
```
[{
    id : int,
    user_id: int,
    msg: string,
    img: string,
    created_at: date_time
}]
```

###  채팅 작성
 `POST /chat/:post_id`

#### request parameter
```
{
    user_id: int,
    post_id: int,
    msg: string,
    img: string,
    created_at: date_time
}
```
#### response body
```
Status: 201 Created
```

###  공동구매 참여자 리스트 받아오기
 `GET /chat/:post_id/participant`

#### response body
```
[{
    user_id: int,
    point: int,
}]
```

### 공동 구매 참여자 추가
 `POST /chat/:post_id/participant`
 #### request body
```
{
    user_id: int,
}
```
#### request parameter
```
{
    post_id: int,
}
```
#### response body
```
Status: 200
```
### 공동 구매 취소(나가기)
 `DELETE /chat/:post_id/participant`
#### request body
```
{
    user_id: int,
}
```
#### request parameter
```
{
    post_id: int,
}
```
#### response body
```
Status: 200
```
### 공동 구매 포인트 제출
 `PUT /chat/:post_id/participant/:user_id/point`
#### request body
```
{
    point: int,
}
```
#### request parameter
```
{
    post_id: int,
    user_id: int
}
```
#### response body
```
Status: 200
```