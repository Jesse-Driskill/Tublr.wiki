```js
{
  entities: {
    posts: {
      1: {
        id: 1,
        title: 'hi',
        body: "how do I use the button",
        userId: 11,
      },
      2: {
        id: 2,
        title: "sup",
        body: "sup",
        userId: 25,
      },
      3: {
        id: 3,
        title: "Shower thought",
        body: "I've never seen a pencil sharpener launch itself into space before",
        userId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",       
      },
      25: {
        id: 25,
        username: "blue_toucan",
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    likes: {
        1: {
           id: 1, 
           userId: 2,
           postId: 1
        }
    },
    comments: {
           1: {
           id: 1,
           body: "Nice",
           userId: 2,
           postId: 1

           }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Post body cannot be blank"],
  },
  session: { currentUserId: 25 }
}