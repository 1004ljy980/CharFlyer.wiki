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
```ts
// password는 해쉬값이 들어감.
const UsersSchema = new Schema(
  {
    email: {
      type: String,
      required: true,
      unique: true,
      match:
        /^[0-9a-zA-Z]([-_.]?[0-9a-zA-Z])*@[0-9a-zA-Z]([-_.]?[0-9a-zA-Z])*.[a-zA-Z]{2,3}$/i,
    },
    password: {
      type: String,
      required: true,
    },
    name: {
      type: String,
      required: true,
      unique: true,
      match: /^[가-힣a-zA-Z0-9]{2,8}$/,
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
      validate: [
        (tags: Array<String>) => {
          if (tags.length < 1) return true;

          const maxLength = 10;
          let isWrong = false;

          tags.forEach((tag) => {
            if (tag.length > maxLength) {
              isWrong = true;
              return;
            }
          });

          return isWrong;
        },
      ],
    },
  },
  {
    timestamps: true,
  }
);
```