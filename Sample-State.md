# State Shape 
```Javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username:'firstuser'
        email: 'firstuser@email.com',
        authoredPostIds: [1]
        authoredCommentIds: [1],
        likedPostIds: [1],
        followerIds: [2], 
        followingIds: [2] 
      },
    },
    posts: {
      1: {
        id: 1,
        authorId: 1,
        userId: 1, 
        body: 'I love painting!',
        type: 'text',
        LikedIds: [1],
        commentIds: [1],
      },
    },
    postTags: {
      1: {
        id: 7,
        postId: 8,
        tagId: 3
      },
  },
    likes: {
      1: {
        id: 2,
        postId: 3,
        userId: 1
      },
  },
    comments: {
      1: {
        id: 1,
        postId: 3,
        userId: 1
      },
  },
    follows: {
      1: {
        id: 1,
        followerId: 3,
        followeeId: 1,
        followType: 1,
      },
  },
  ui: {
    modal: null, 
    nav: null, 
    postIndex: null 
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { 
    id: 1
 }
}
```