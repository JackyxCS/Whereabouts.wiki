# State Shape

```javascript
{
  users: {
    1: {
      id: 1,
      username: "Demo",
      email: "demo@aa.io",
      profile_picture: "url",
    },
  },
  locations: {
    1: {
      id: 1,
      lat: 40.000421,
      lng: 28.41234,
    }
  },
  posts: {
    1: {
      id: 1,
      user_id: 1,
      image_1: "image/src",
      image_2: "image/src",
      image_3: "image/src",
      image_4: "image/src",
      image_5: "image/src",
      # image_urls: [1, 2, 3, 4, 5],
      description: "Really Creepy Place",
      # like_count: 376,
      liker_ids: [1, 2, 3],
    }
  },
  comments: {
    1: {
      id: 1,
      comment: "this is a comment",
    }
  },
  session: {
    user: {
      id: 1,
      name: 'Demo'
    }
  },
  errors: [
    "Unauthorized",
    "Incorrect username/password combination",
    "Title cannot exceed 20 characters in length"
  ]
}
```