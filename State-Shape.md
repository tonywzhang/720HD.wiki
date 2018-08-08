  ```js
  {
  entities: {
    photos: {
      1: {
        id: 1,
        authorId: 1,
        description: "2009 NBA Draft",
        location: "Madison Square Garden - New York City"
      },
      
      2: {
        id: 2,
        authorId: 2,
        description: "2007 NBA Draft",
        location: "Madison Square Garden - New York City"
      },
      
      3: {
        id: 3,
        authorId: 2,
        description: "Team USA Practice 2018",
        location: "Las Vegas, NV" 
      }
    },
    likes: {
      1: {
        id: 1,
        photoId: 1,
        userId: 32
      },
      2: {
        id: 2,
        photoId: 2,
        userId: 32
      }  
    }
    follows: {
      1: {
        id: 1,
        userId: 32
      },
      2: {
        id: 2,
        userId: 32
      }  
    }
    users: {
      1: {
          id: 1,
          name: "Stephen Curry",
          email: "stephencurry30@gmail.com"
      },
      2: {
        id: 2,
        name: "Kevin Durant",
        email: "kevindurant35@gmail.com"
      },
      32: {
        id: 32,
        name: "Tony Zhang",
        email: "tonywzhang@gmail.com"
      }
    },
  ui: {
    loading: true/false
  },
  errors: {
   login: ["Incorrect username/password combination"]
  }
  session: {currentUserId: 32}
  }





  ```