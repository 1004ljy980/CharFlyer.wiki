# Schemas
데이터베이스 스키마들을 정리해놓은 문신입니다.

### IntroductionPosts
```js
const IntroductionPostsSchema = new Schema(
  {
    author: {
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
      required: true,
    },
    tags: {
      type: Array,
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
const UsersSchema = new Schema(
  {
    name: {
      type: String,
      required: true,
      maxlength: 12,
    },
    profileImage: {
      type: String,
    },
    introducition: {
      type: String,
      maxlength: 100,
    },
    introductionPostsList: {
      type: Array,
    },
    preferredTags: {
      type: Array,
    },
  },
  {
    timestamps: true,
  }
);
```