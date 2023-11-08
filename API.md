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
프론트엔드에서는 API를 @/utils/api/Fetcher.ts 파일에서 다룹니다.<br>
본 프로젝트에서는 기존 Next.js 13 fetch 함수를 변형한 `easyFetch.ts` 의 커스텀 함수를 사용합니다.
```ts
// easyFetch header
const header = {
  GET: {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json',
    },
  },
  POST: {
    method: 'POST',
    headers: {
      // 'Content-Type': 'multipart/form-data'
      // 해당 값은 encType에 의해 자동으로 지정될 것임.
    },
  },
};

// 커스텀 fetch 함수
type TypeHeader = {
  method: string;
  headers: HeadersInit;
};
export const easyFetch = async (
  url: string,
  route: string,
  header: TypeHeader,
  params: string = '',
  options?: object
) => {
  const response = await fetch(`${url}${route}?${params}`, {
    ...header,
    ...options,
  });
  const data = await response.json();

  return { data: data, status: response.status };
};

// 각 method에 따른 함수
export const get = async (
  url: string,
  route: string,
  params?: string,
  options?: object
) => {
  return easyFetch(url, route, header.GET, params, options);
};
export const post = async (
  url: string,
  route: string,
  data: any,
  params?: string,
  options?: object
) => {
  return easyFetch(url, route, header.POST, params, { ...options, body: data });
};
```
기존 fetch의 3가지 단점을 개선하였습니다.
1. response.json()을 내부에서 수행한다.
2. header 객체를 통해 간단히 GET, POST 등의 메소드를 및 헤더를 설정한다.
3. data와 status를 한 번에 반환한다.

`TypeResponse`는 data에 `{message : string}`, response 자체에 `{status : number}`를 추가하는 제네럴 타입입니다.<br>
타입의 내용은 다음과 같습니다.
```ts
type TypeResponse<T> = {
  data: T & { message: string };
  status: number;
};
```
`easyFetch.ts` 함수와 `TypeResponse`를 응용하여 작성하는 최종 예시는 다음과 같습니다.
```ts
export async function postLogin(
  formData: FormData
): Promise<TypeResponse<object>> {
  const data = await post(URL, API_ROUTES.SESSION, formData);

  return data;
}
```