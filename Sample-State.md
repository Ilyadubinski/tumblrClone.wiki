# State Shape 
```Javascript
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "what is the difference between a senator and a congressman?",
        authorId: 11,
      },
      2: {
        id: 2,
        body: "'reverse engineer' = 'look at the solutions'",
        authorId: 25,
      },
      3: {
        id: 3,
        body: "Why isn't there a tinder but for fighting?",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "Man_Who_Traps",
        email: "lonelyboy@aol.com",        
      },
      25: {
        id: 25,
        username: "Crow_Face",
        email: "soccerturtle93@aol.com",
      }
      19: {
        id: 19,
        username: "unidimmensional_person",
        email: "notinteresting@aol.com",
      }
    },
    Likes: {
      10: {
        user_id: 11,
        post_id: 1,
      },
      11: {
        user_id: 25,
        post_id: 1,
      },
      12: {
        user_id: 25,
        post_id: 3,
      },
    }
    Follows: {
      10: {
        follower_id: 11,
        following_id: 25,
      },
      11: {
        follower_id: 25,
        following_id: 11,
      },
      12: {
        follower_id: 25,
        following_id: 19,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["post body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```