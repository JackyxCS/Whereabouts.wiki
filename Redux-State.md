# State Shape

```javascript
{
  users: {
    1: {
      id: 1,
      username: "Demo",
      email: "demo@aa.io",
      profile_picture: "url",
      current_location: ["lat", "lng", "rad"],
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
      image_urls: [1, 2, 3, 4, 5],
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