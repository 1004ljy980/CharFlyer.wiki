# Schemas
데이터베이스 스키마들을 정리해놓은 문신입니다.

### IntroductionPosts
```js
const IntroductionPostsSchema = new Schema(
  {
    introductionPostId: {
      type: Number,
      required: true,
      unique: true,
    },
    authorId: {
      type: Schema.Types.ObjectId,
      ref: 'User',
      required: true,
    },
    title: {
      type: String,
      required: true,
      maxlength: 50,
    },
    thumbnail: {
      type: String,
      required: true,
    },
    content: {
      type: String,
      required: true,
    },
    summary: {
      type: String,
      maxlength: 100,
    },
    category: {
      type: String,
      enum: ['character', 'goods'],
      required: true,
    },
    tags: {
      type: Array<String>,
    },
    views: {
      type: Number,
      default: 0,
    },
  },
  {
    timestamps: true,
  }
);
```

### Users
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