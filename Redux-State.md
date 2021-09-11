# State Shape

```javascript
{
  users: {
    1: {
      id: 1,
      username: "Demo",
      email: "demo@aa.io",
      profile_picture: "url",
      user_location: ["lat", "lng", "rad"],
    },
  },
  missions: {
    1: {
      id: 1,
      user_id: 1,
      mission_location: ["lat", "lng"],
    }
  },
  posts: {
    1: {
      id: 1,
      user_id: 1,
      image_urls: [1, 2, 3, 4, 5],
      post_location: ["lat", "lng"],
      description: "Really Creepy Place",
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
  }
}
```