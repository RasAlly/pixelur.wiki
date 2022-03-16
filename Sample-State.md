## Sample State
```js
{
  entities: {
    posts: {
      1: {
        id: 1,
        title: "pixelur is the best",
        creatorId: 9,
        imageUrl: sample.png,
        tagIds: [1, 2],
        numVotes: [23, 5] //first num == upvotes : second num == downvotes
      },
      2: {
        id: 2,
        title: "check out this funny meme",
        creatorId: 17,
        imageUrl: sample.png,
        numVotes: [235, 43]
      },
      3: {
        id: 3,
        title: "I love apples",
        creatorId: 9,
        imageUrl: sample.png,
        tagIds: [1],
        numVotes: [79, 7]
      }
    },
    users: {
      9: {
        id: 9,
        username: "user162", 
        email: "user162@gmail.com",
        postIds: [1, 3]

      },
      17: {
        id: 17,
        username: "user823",
        email: "user823@gmail.com",
        postIds: [2]
      }
    },
    comments: {
        1: {
           id: 1, 
           body: "I agree!!",
           commenterId: 17,
           postId: 1
        }
    },
    tags: {
        1: {
           id: 1, 
           title: "funny",
           postIds: [1, 3]
        }
        2: {
           id: 1, 
           title: "news",
           postIds: [1]
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 17 }
}
```