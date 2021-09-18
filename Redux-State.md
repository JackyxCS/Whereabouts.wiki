# State Shape

```javascript
{
  users: {
    1: {
      email: "demo@aa.io",
      id: 1,
      profile_picture: "url",
      user_lat: 29.692532,
      user_lng: -69.990997,
      user_radius: 68
      username: "Demo"
    },
  },
  missionsReducer: {
    1: {
     created_at: "Sat, 18 Sep 2021 23:36:00 GMT"
     id: 1
     mission_lat: 29.571741442863573
     mission_lng: -69.09659102179731
     user_id: 1
    },
    2: {
     created_at: "Sat, 18 Sep 2021 23:36:00 GMT"
     id: 2
     mission_lat: 29.9238226532324
     mission_lng: -70.73586255719331
     user_id: 1
    },
   3:{
    created_at: "Sat, 18 Sep 2021 23:36:00 GMT"
    id: 3
    mission_lat: 29.563425858606514
    mission_lng: -71.08211129507073
    user_id: 1
    },
  },
missions:{
  0:{
    created_at: "Sat, 18 Sep 2021 23:36:17 GMT"
    id: 257
    mission_lat: 29.571741442863573
    mission_lng: -69.09659102179731
    user_id: 1
  },
},
  posts: {
   1: {
    created: "Mon, 13 Sep 2021 18:10:23 GMT"
    description: "text"
    id: 1
    user_id: 1
    image_1: "aws-url"
    image_2: "aws-url"
    image_3: "aws-url"
    image_4: null
    image_5: null
    post_lat: 40.653449
    post_like_user_id_list: [2, 3, 4, 5]
    post_lng: -73.853692
    user_details:{
       email: "demo@aa.io",
       id: 1,
       profile_picture: "aws-url",
       user_lat: 29.692532,
       user_lng: -69.990997,
       user_radius: 68,
       username: "Demo"
    },
  },

  comments: {
  1:{
    comment: "❤️"
    id: 1
    post_id: 16
    user_id: 1
    username: "Demo"
    user_details:{
      email: "demo@aa.io"
      id: 1
      profile_picture: "https://whereaboutsbucket.s3.amazonaws.com/59c3ae96d879884a19cb3798_170921-jordan-crying_1.png"
      user_lat: 29.692532
      user_lng: -69.990997
      user_radius: 68
      },
   },
  },
  session: {
    user: {
      id: 1
      profile_picture: "https://whereaboutsbucket.s3.amazonaws.com/59c3ae96d879884a19cb3798_170921-jordan-crying_1.png"
      user_lat: 29.692532
      user_lng: -69.990997
      user_radius: 68
      username: "Demo"
    },
  },
}
```