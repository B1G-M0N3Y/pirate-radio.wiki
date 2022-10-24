# Session
```js
{session:{
  user: {
    id: int,
    firstName: String,
    lastName: String,
    email: String,
    username: String
  }
} 
```
# Songs
```js 
{songs: 
  id:{
    id: int,
    albumId: int,
    userId: int,
   title: String,
    description: String,
    url: String,
    imageUrl: String,
    createdAt: String,
    updatedAt: String,
    Artist:{
      id: int
      username: String
      imageUrl: String
    }
  },
  singleSong:{
    id: int,
    albumId: int,
    userId: int,
    title: String,
    description: String,
    url: String,
    imageUrl: String,
    createdAt: String,
    updatedAt: String,
  }
}
```
# Comments
```js
{comments:
  id:{
    id: int,
    songId: int,
    userId: int,
    body: String,
    createdAt(pin): String,
    updatedAt(pin): String,
    User: {
      id: int,
      username: String, 
      imageUrl: String    
    }
  }
}
```
# Audio
```js
{audio: {
  currentAudio: {
    id: int,
    albumId: int,
    userId: int, 
    title: String,
    description: String,
    url: String,
    imageUrl: String,
    createdAt: String,
    updatedAt: String,
    Artist: User: {
      id: int,
      username: String, 
      imageUrl: String    
    },
    Album: {
      id: int,
      title: String,
      imageUrl: String
    }
   }
 }
}
```

# Artists
```js
{artists: 
  id:{
    id: int,
    albumId: int,
    userId: int,
   title: String,
    description: String,
    url: String,
    imageUrl: String,
    createdAt: String,
    updatedAt: String,
    Artist:{
      id: int
      username: String
      imageUrl: String
    }
  },
  singleArtist:{
    id: int,
    albumId: int,
    userId: int,
    title: String,
    description: String,
    url: String,
    imageUrl: String,
    createdAt: String,
    updatedAt: String,
  }
}
```

# Search
```js
{search: {
  id:{
    id: int,
    albumId: int,
    userId: int,
    title: String,
    description: String,
    url: String,
    imageUrl: String,
    createdAt: String,
    updatedAt:"2022-10-13T17:19:33.993Z",
    Artist: {
      id: int,
      username: String,
      imageUrl: String
  },
  id:{
    id: int,
    firstName: String,
    lastName: String,
    username: String,
    imageUrl: String
  }
}
```

# Albums
```js
{albums: {
  id: {
    id: int,
    userId: int,
    title: String,
    description: String,
    imageUrl: String,
    createdAt: String,
    updatedAt: String
  }
}
```