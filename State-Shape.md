```
store = {
  session: {
    user: {
      id,
      username,
      email,
      lat,
      long
    }
  },
  images: {
    selectedImage: {
      id,
      userId,
      collectionId,
      imageUrl,
      imageTitle,
      imageDescription,
      createdAt,
      updatedAt
    }
  },
  collections: {
    id,
    userId,
    imageId,
    title,
    createdAt,
    updatedAt
  },
  map: {
    viewport,
  },
}
```