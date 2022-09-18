

# AIRBNB REDUX STORE SHAPE:

store = {

  session: {}, // holds the slice of state with current session info
## SPOTS:
  spots: {

    allSpots: { // GET ALL SPOTS

      [spotId]: { // each spot has a spotId and its associated data
        spotInfo, // include as an array of objects
      }

    },

    spot: {  //  GET SPOT DETAILS OF A SPOT BY SPOT ID:
      spotInfo, // include all the spot's info/details
      SpotImages: [spotImages], // include associated spotimages objects as a nested array
      Owner: {
        ownerInfo, // include associated owner info as a nested obj
      },

    },

    spotsOwnedByUser: { // GET ALL SPOTS OWNED BY THE CURRENT USER:
    spots: {
        [spotInfo] // include all spot details as objects in an array
    }
    }
  },
## REVIEWS:
  reviews: { // WHEN FINDING ALL REVIEWS OF A SPOT BY SPOTID:

    spot: {

      reviewId: { // a review's info is associated with a reviewId
        reviewInfo,
        User: { // we want to display associated user's info as a nested object
          userInfo,
        },

        ReviewImages: [ReviewImages], // include nested array of reviewimage obj acc to reviewImageId
      }

    },

    user: { // GET ALL REVIEWS Of A SPECIFIC USER:
      [reviewId]: { // get the review into and include the user info obj within it
        reviewInfo,
        User: {
          userInfo,
        },
        Spot: { // get associated spot's details
          spotInfo,
        },
        ReviewImages: [ReviewImages], // include an array of associated review images
      }
    }
  }
};
```
