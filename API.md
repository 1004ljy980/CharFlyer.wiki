# API
API 관련 내용을 정리해놓은 문서입니다.

## introductionPosts
### GET
|주소|내용|비고|
|----|---|---|
|GET api/introduction-posts|소개 글 리스트를 받아옵니다.|개발 X|
|GET api/introduction-posts/[postId]|소개 글 하나의 상세 사항을 받아옵니다.|개발 X|

### POST
|주소|내용|비고|
|----|---|---|
|POST api/introduction-posts|소개 글 하나를 추가합니다.|개발 X|

### interface
<details>
<summary>접기/펼치기</summary>

```js
import { ObjectId } from 'mongoose';

interface IntroductionPost {
  author: ObjectId;
  title: string;
  thumbnail: string;
  content: string;
  summary: string;
  category: string;
  tags: Array<String>;
  views: number;
  timestamps: string;
}

export type TypeIntroductionPostList = Pick<
  IntroductionPost,
  | 'author'
  | 'title'
  | 'thumbnail'
  | 'summary'
  | 'category'
  | 'tags'
  | 'views'
  | 'timestamps'
>;

export type TypeIntroductionPost = Pick<
  IntroductionPost,
  | 'author'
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
|GET api/users|유저 리스트를 받아옵니다.|개발 X|
|GET api/introduction-posts/[postId]|유저 한명의 상세 사항을 받아옵니다.|개발 X|

### POST
|주소|내용|비고|
|----|---|---|
|POST api/users|유저 한명을 추가합니다.|개발 X|

### interface
<details>
<summary>접기/펼치기</summary>

```js
// email, password 64자는 프론트엔드에서 관리. (password는 해쉬값이 들어 갈 것)
const UsersSchema = new Schema(
  {
    email: {
      type: String,
      required: true,
    },
    password: {
      type: String,
      required: true,
    },
    name: {
      type: String,
      required: true,
      maxlength: 12,
    },
    profileImage: {
      type: String,
    },
    introduction: {
      type: String,
      maxlength: 100,
    },
    introductionPostsList: {
      type: [
        {
          type: Schema.Types.ObjectId,
          ref: 'IntroductionPost',
        },
      ],
    },
    preferredTags: {
      type: Array<String>,
    },
  },
  {
    timestamps: true,
  }
);

```
</details>