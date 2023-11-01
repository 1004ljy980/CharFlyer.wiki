# API
API 관련 내용을 정리해놓은 문서입니다. 해당 문서는 다음과 같은 순서를 가집니다. <br>

1. **RESTful API**  백엔드에서 작성된 RESTful API입니다.
    * **interface** 프론트엔드에서 사용되는 해당 API에 관한 타입입니다.
2. **프론트단의 API 사용** Fetcher의 사용법에 관하여 정리해 놓았습니다.



## RESTful API
### introductionPosts
#### GET
|주소|내용|비고|
|----|---|---|
|GET api/introduction-posts|소개 글 리스트를 받아옵니다.|개발 O|
|GET api/introduction-posts/[postId]|소개 글 하나의 상세 사항을 받아옵니다.|개발 X|

#### POST
|주소|내용|비고|
|----|---|---|
|POST api/introduction-posts|소개 글 하나를 추가합니다.|개발 O|

#### interface
<details>
<summary>접기/펼치기</summary>

```js
interface IntroductionPost {
  id: String;
  introductionPostId: String;
  authorId: String;
  authorName: String;
  authorImage: String;
  title: String;
  thumbnail: String;
  content: String;
  summary: String;
  category: String;
  tags: String[];
  views: Number;
  timestamps: String;
}

export type TypeIntroductionPostList = Pick<
  IntroductionPost,
  | 'id'
  | 'introductionPostId'
  | 'authorId'
  | 'authorName'
  | 'authorImage'
  | 'title'
  | 'thumbnail'
  | 'summary'
  | 'category'
  | 'tags'
  | 'views'
  | 'timestamps'
>;

export type TypeIntroductionPostDetail = Pick<
  IntroductionPost,
  | 'id'
  | 'introductionPostId'
  | 'authorId'
  | 'authorName'
  | 'authorImage'
  | 'title'
  | 'thumbnail'
  | 'content'
  | 'summary'
  | 'category'
  | 'tags'
  | 'views'
  | 'timestamps'
>;
```
</details>

---

### users
#### GET
|주소|내용|비고|
|----|---|---|
|GET api/users?email=[email]|해당 이메일이 존재하는지 확인합니다.|개발 O|
|GET api/users?name=[name]|해당 닉네임이 존재하는지 확인합니다.|개발 O|
|GET api/users/[userId]|유저 한명의 상세 사항을 받아옵니다.|개발 X|

#### POST
|주소|내용|비고|
|----|---|---|
|POST api/users|유저 한명을 추가합니다.|개발 O|

#### interface
<details>
<summary>접기/펼치기</summary>

```js
interface User {
  email: String;
  password: String;
  name: String;
  profileImage: String;
  introduction: String;
  introductionPostsList: Array<ObjectId>;
  preferredTags: Array<String>;
}

export type TypeUser = Pick<
  User,
  | 'email'
  | 'password'
  | 'name'
  | 'profileImage'
  | 'introduction'
  | 'introductionPostsList'
  | 'preferredTags'
>;

export type TypeAuthor = Pick<User, 'name' | 'profileImage'>;
```
</details>

---

## 프론트단의 API 사용
프론트엔드에서는 API를 @/utils/api/Fetcher.ts 파일에서 다룹니다. 기본적으로 다음과 같은 코드 예시를 가집니다.
```ts
const URL = `${protocol}://${DOMAIN}:${PORT}/api`;
const GET = {
  method: 'GET',
  headers: {
    'Content-Type': 'application/json',
  },
};

export async function getIntroductionPostsList(
  page: number = 0
): Promise<TypeIntroductionPostList[]> {
  const response = await fetch(`${URL}${API_ROUTES.INTRODUCNTION_POSTS}`, {
    ...GET,
    cache: 'no-store',
  });

  return response.json();
}
```
Next.js 13에 내장되어있는 fetch를 사용합니다. fetch의 구성은 다음과 같습니다.
```ts
fetch(`${도메인}${라우팅주소}`, {...헤더상수, 캐시여부})
```

TypeResponse는 `{ status : number, message : string }`을 가진 타입입니다.<br>
해당 타입을 사용하는 예시는 다음과 같습니다.
```ts
export async function postUser(
  formData: FormData
): Promise<TypeUser & TypeResponse> {
  ...
  const data = await response.json();

  return { ...data, status: response.status };
}
```
해당 타입을 사용하는 Fetcher 함수는 내부적으로 data를 계산 후 status를 추가하여 반환합니다.