# API
API 관련 내용을 정리해놓은 문서입니다.

## introductionPosts
### GET
|주소|내용|비고|
|----|---|---|
|GET api/introduction-posts|소개 글 리스트를 받아옵니다.|개발 O|
|GET api/introduction-posts/[postId]|소개 글 하나의 상세 사항을 받아옵니다.|개발 X|

### POST
|주소|내용|비고|
|----|---|---|
|POST api/introduction-posts|소개 글 하나를 추가합니다.|개발 O|

### interface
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

## users
### GET
|주소|내용|비고|
|----|---|---|
|GET api/users|유저 리스트를 받아옵니다.|개발 O|
|GET api/users?email=[email]|해당 이메일이 존재하는지 확인합니다.|개발 X|
|GET api/users?name=[name]|해당 닉네임이 존재하는지 확인합니다.|개발 X|
|GET api/users/[userId]|유저 한명의 상세 사항을 받아옵니다.|개발 X|

### POST
|주소|내용|비고|
|----|---|---|
|POST api/users|유저 한명을 추가합니다.|개발 O|

### interface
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