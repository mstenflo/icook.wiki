```{
  entities: {

      1: {
        id: 1,
        title: "Build a boat"
        category: "Construction"
        body: "Here are the instructions on how to build a boat",
        authorId: 3,
      },
     2: {
        id: 2,
        title: "Make a paper airplane"
        category: "Crafts"
        body: "Directions...",
        authorId: 14,
      },
      3: {
        id: 3,
        title: "Learn to Dance"
        category: "Fitness"
        body: "Here are the instructions on how to build a boat",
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
        body: "Works perfectly"
      },
      11: {
        userId: 14,
        projectId: 1,
        body: "Mine sank"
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
}```