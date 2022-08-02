```
store = {
    session: {},
    spots: {
        spotId: {
            spotData,
            reviews:{
                reviewId: {
                        reviewData,
                        user: {userData for who reviewed}
                    }
            },
            images: {normalizedImageData}
        },
        optionalOrderedList: []
    },
    reviews: {
        reviewId: {
            reviewData,
            user: {userData of user that reviewed}.
            spot: {spotData for the review}
        },
        optionalOrderedList: []
    }
}
```