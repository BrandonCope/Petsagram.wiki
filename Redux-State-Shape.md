```
{
  sessionState: 
    {
    id : 1,
    username: Demo-lition
    email: Demo@Demo.Demo
    },
  imageState: 
    { 
    1: {	
      id: 1,
      image: "Given from s3",
      summary : “string”,
      user: {
        id:1
        username : Demolition
      }
    },
    2: { 
      id: 2,
      image: "given from s3",
      summary: "string",
      user: {
        id:1
        username : Demolition
      }
    }
  }
  commentState:
    {
    1: {
      id:1,
      image_id:1,
      content: "string",
      user: {
        id:1
        username : Demolition
      }
    },
    2: {
      id:2
      image_id:2,
      content: "string",
      user: {
        id:1
        username : Demolition
      },
    }
  },
  likeState: b
  {
  1: {
    id:1,
    user_id:1
    image_id:1 
    },
  2: {
    id:2,
    user_id:2
    image_id:2 
    }
  },
  followsState: 
  {
    followers:[users]
    followed_by: [users]
  }
}
```