```js
{
  entities: {
    recipes: {
      1: {
        id: 1,
        title: "Chocolate Chip Cookies"
        category: "Desserts"
        body: "Here are the instructions on how to bake some delicious cookies",
        authorId: 3,
      },
     2: {
        id: 2,
        title: "Lasagna"
        category: "Main dish"
        body: "Directions...",
        authorId: 14,
      },
      3: {
        id: 3,
        title: "Saffron Risotto"
        category: "Main dish"
        body: "Here are the instructions on how to cook risotto",
        authorId: 3,
      }
    },
    users: {
      3: {
        id: 3,
        username: "outdoorsman"      
      },
      14: {
        id: 14,
        username: "jimmy",
        authoredChirpIds: [2]
      }
    },
    comments: {
      6: {
        userId: 3,
        projectId: 1,
        body: "Delicious"
      },
      11: {
        userId: 14,
        projectId: 1,
        body: "too sweet"
      },
      12: {
        userId: 14,
        projectId: 3,
        body: "So hard!"
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    projectForm: ["Project body cannot be blank"],
  },
  session: { currentUserId: 14 }
}