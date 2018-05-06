```JS
{
  entities: {
    posts: {
      1: {
        id: 1,
        image_url: "assets/images/1",
        user_id: 11,
        like_ids: [2,6],
	      comment_id: [1,2],
        // postable_id: [4,5],
        // postable_type: "image, video",
        // current_user_likes allows us to know whether to post or delete a user's like!
        current_user_likes: false
      },
      2: {
        id: 2,
        image_url: " assets/images/2",
        author_id: 25,
        like_ids: [5],
        comment_id: [1,2,3],
        // postable_id: [6],
        // postable_type: "video",
        current_user_likes: true
      },
      3: {
        id: 3,
        image_url: " assets/images/3",
        user_id: 25,
        like_ids: [],
	      comment_id: [],
        // postable_id: [7],
        // postable_type: "image"
        current_user_likes: true
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
	      full_name: "Blue Macaw",
        avatar_url: http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-.jpg,
	      posts_ids: [1,2],
        follow_ids: [1,2]
      }
      23: {
        id: 23,
        username: "blue_parakeet",
	      full_name: "Blue Parakeet",
        avatar_url: https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg,
	      posts_ids: [3],
        follow_ids: [1,2,3]
      },
      25: {
        id: 25,
        username: "blue_toucan",
	      full_name: "Blue Toucan ",
        avatar_url: https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg,
	      post_ids: [],
        follow_ids: [3]
      },
    }
    comments: {
      3: {
        id: 3,
        body: "something something",
	      user_id: 11,
        post_id: 1,
	      like_ids: [1]
      },
      5: {
        id: 5,
        body: "that’s a bad photo",
	      user_id: 25,
        post_id: 3,
	      like_ids: []
      }
    }
    follows: {
      1: {
        id: 1,
        followee_id: 11,
        follower_id: 23
      },
      2: {
        id: 2,
        followee_id: 23,
        follower_id: 11
      },
      3: {
        id: 3,
        followee_id: 23,
        follower_id: 25
      }
    }
    likes: {
      1: {
        id: 1,
        liker_id: 11
      },
      2: {
        id: 2,
        liker_id: 11
      },
      5: {
        id: 5,
        liker_id: 23
      },
      6: {
        id: 6,
        liker_id: 25
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["postable_id cannot be blank"],
  },
  session: { id: 23 }
}

```
