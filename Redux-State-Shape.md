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
  likeState: 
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
    1: {
      id:1,
      target_id:2
      user_id:1,
      target: {
        id: 2,
        username:
      },
      user: {
        id: 1,
        username:
      }
    },
    2: {
      id:2,
      target_id:1
      user_id:2
      target: {
        id: 1,
        username: Demo-lition
      },
      user: {
        id: 2,
        username: Demo2
      }
    },
    3: {
      id:3,
      target_id:1
      user_id:3
      target: {
        id: 1,
        username: Demo-lition
      },
      user: {
        id: 3,
        username: Demo3
      }	
    },
  }
}
```