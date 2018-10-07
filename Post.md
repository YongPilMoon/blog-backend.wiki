## PostList 
### GET 
> /api/posts

 모든 게시물 데이터를 가지고 옵니다.

### Response
```javascript
[
    {
        "_id": "5b2130e8b809037860cf06c9",
        "tags": [],
        "publishedDate": "2018-04-07T08:20:01.222Z",
        "title": "왜 export default const a = { } 는 안될까?",
        "body": "https://stackoverflow.com/questions/36261225/why-is-export-default-const-invalid",
        "__v": 0
    },
    {
        "_id": "5b1cfe67b809037860cf06c8",
        "tags": [],
        "publishedDate": "2018-04-07T08:20:01.222Z",
        "title": "[카카오 신입 공채 1차 ] 7. 추석 트래픽(난이도: 상)",
        "body": "### [문제 보기](http://tech.kakao.com/2017/09/27/kakao-blind-recruitment-round-1/)\n\n```javascript\nconst input = [ \"2016-09-15 20:59:58.233 1.181s\", \"2016-09-15 20:59:58.299 0.8s\", \"2016-09-15 20:59:58.688 1.041s\", \"2016-09-15 20:59:59.591 1.412s\", \"2016-09-15 21:00:00.464 1.466s\", \"2016-09-15 21:00:00.741 1.581s\", \"2016-09-15 21:00:00.748 2.31s\", \"2016...",
        "__v": 0
    }
]   
```

## PostWrite 
### POST 
> /api/posts

 게시물 데이터를 입력합니다.
### Request
#### Headers
| key | type | description |
|----------------|--------|------------------------|
| Token<br> (required) | string | 로그인시 발급되는 토큰 |

#### Body Parameters
| key | type | description |
|----------------|--------|------------------------|
| title<br> (required) | string | 게시물 제목 |
| body<br> (required) | string | 게시물 내용 |
| tags<br> (required) | string array | 게시물 태그(","으로 구분) |

### Response
```javascript
{
    "tags": [
        "etc"
    ],
    "publishedDate": "2018-06-24T07:39:35.087Z",
    "_id": "5b2f863b592d1ee08a3621e7",
    "title": "안녕",
    "body": "하세요",
    "__v": 0
}  
```

## PostUpdate
### PATCH
> /api/posts

 게시물 데이터를 수정합니다.
### Request
#### Headers
| key | type | description |
|----------------|--------|------------------------|
| Token<br> (required) | string | 로그인시 발급되는 토큰 |

#### Body Parameters
| key | type | description |
|----------------|--------|------------------------|
| title<br> | string | 게시물 제목 |
| body<br>  | string | 게시물 내용 |
| tags<br>  | string array | 게시물 태그(","으로 구분) |
| mainImg<br>  | string | 게시물 대표 이미지 |

### Response
```javascript
{
    "tags": [
        "etc"
    ],
    "publishedDate": "2018-06-24T07:39:35.087Z",
    "_id": "5b2f863b592d1ee08a3621e7",
    "title": "안녕",
    "body": "하세요",
    "mainImg": "https://res.cloudinary.com/daqk5u0dg/image/upload/v1536911839/sample.jpg",
    "__v": 0
}  
```