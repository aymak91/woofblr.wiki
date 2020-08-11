```javascript
{
    entities: {
      users: {
        1: {
          id: 1,
          username: "lotushowls",
          email: "lotus@woofmail.com",
          followedByIds: [2,3],
          followIds: [2],
          postIds: [1],
          likes: []
        },
        2: {
          id: 2,
          username: "puddles",
          email: "puddles@woofmail.com",
          followedByIds: [1],
          followIds: [],
          postIds: [2],
          likes: [1]
        },
        3: {
          id: 3,
          username: "dixie_doge",
          email: "dixie@woofmail.com",
          followedByIds: [],
          followIds: [1],
          postIds: [],
          likes: [1, 2]
        }
      },
      posts: {
        1: {
          id: 1,
          type: "text",
          title: "It was raining cats and dogs",
          body: "I stepped in a poodle.",
          attachments: [],
          likesIds: [2, 3],
          authorId: 1      
        },
        2: {
          id: 2,
          type: "text",
          title: "Met the Loch Ness Monster today",
          body: "I was terrier-fied!",
          attachments: [], 
          likesIds: [3],
          authorId: 2 
        },
        3: {
          id: 3,
          type: "photo",
          title: "",
          body: "Doge coin mining!",
          attachments: [],
          likesIds: [3],
          authorId: 2 
        }
      },
      likes: {
        1: {
          id: 1,
          postId: 1,
          userId: 2
        },
        2: {
          id: 2,
          postId: 2,
          userId: [1,3]
        },
      },
    },
    ui: {
    },
    errors: {
      login: ["Invalid credentials"],
      posts: ["Post can't be blank"],
    },
    session: { currentUserId: 1 }
  }
```