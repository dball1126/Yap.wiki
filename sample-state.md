```js
{
  entities: {
    businesses: {
      1: {
        id: 1,
        body: "Business 1",
        description: "small snippet",
        images: [11],
        longitude: 37.774929,
        latitude: -122.419328,
      },
      2: {
        id: 2,
        name: "Business 2",
        description: "small snippet",
        images: [25],
        longitude: 37.774929,
        latitude: -122.41923218,
      },
      3: {
        id: 3,
        name: "Business 3",
        description: "small snippet",
        images: [11],
        longitude: 37.774929,
        latitude: -122.41232418,
      }
    },
  }
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        reviews: [1],
        profile_image: 1
      },
      25: {
        id: 25,
        username: "buddy",
        reviews: [1],
        profile_image: 2
      }
    },
    Categories: {
      1: {
        id: 11,
        username: "chinese",
        business_ids: [1],
        profile_image: 1
      },
      2: {
        id: 12,
        username: "italian",
        business_ids: [1],

      }
    },
    Reviews: {
      10: {
        id: 11,
        body: 1,
        author_id: 1,
        image: 1,
      },
      11: {
        id: 25,
        body: 1,
        author_id: 2,
        image: 1,
      },
      12: {
        id: 25,
        body: 1,
        author_id: 3,
        image: 3,
      },
    }
  },
  Business Categories: {
      1: {
        id: 1,
        business_id: 1,
        category_id: 2,
      },
      2: {
        id: 2,
        business_id: 1,
        category_id: 2,

      }
    },
  ui: {
    loading: true/false
  },
  errors: {
    User: ["Incorrect username/password combination"],
    Session: ['invalid credentials'],
    reviews: ['body is required, input field is invalid']

  },
  session: { currentUser }
}
```