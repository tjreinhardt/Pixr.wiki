```
store = {
  session: {
    user: {
      id,
      username,
      email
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
      lat,
      lng,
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