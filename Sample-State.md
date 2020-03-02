# State Shape 
```Javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        url:'firstuser'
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
    Post_Tags: {
      1: {
        id: 7,
        post_id: 8,
        tag_id: 3
      },
  },
    Likes: {
      1: {
        id: 2,
        post_id: 3,
        user_id: 1
      },
  },
    Comments: {
      1: {
        id: 1,
        post_id: 3,
        user_id: 1
      },
  },
    Follows: {
      1: {
        id: 1,
        follower_id: 3,
        followee_id: 1,
        follow_type: 1,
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