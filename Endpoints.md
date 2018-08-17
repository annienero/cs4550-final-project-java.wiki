# Music Key:
getMusicKey: @GetMapping("/api/musickey")

# User:
createUser: @PostMapping("/api/user")

**When creating an artist, username should be a string matching the artist's full name as a string, including spaces.**

findAllUsers: @GetMapping("/api/user")

findUserById: @GetMapping("/api/user/{id}")

updateUser: @PutMapping("/api/user/{id}")

findUserByUsername: @GetMapping("/api/user/username/{username}")

register: @PostMapping("/api/register")

login: @PostMapping("/api/login")

logout: @PostMapping("/api/logout")

getCurrentUser: @GetMapping("/api/profile")

deleteUser: @DeleteMapping("/api/user/{userId}")

# Song:
findAllSongs: @GetMapping("/api/song")

findAllSongsWithKeyword: @GetMapping("/api/song/search/{keyword}")

**This method searches using songId, which is title-artist with no whitespace.**

findSongById: @GetMapping("/api/song/{id}")

findSongBySongId: @GetMapping("/api/song/songId/{songId}")

**Where songId is title-artist with no whitespace.**

createSongByArtist: @PostMapping("/api/artist/song/")

**This method should only be used by a logged in user with role "ARTIST". It will get the artist from the session and add this song to the artist's list of songs.**

createSong: @PostMapping("/api/song")

**This method expects an artistName field. This name should be a string matching the artist's full name as a string, including spaces. If the artist exists as a user, this song will be added to their list of songs.**

updateSong: @PutMapping("/api/song/{id}")

deleteSong: @DeleteMapping("/api/song/{id}")

# Review
findAllReviews: @GetMapping("/api/review")

findReviewById: @GetMapping("/api/review/{id}")

createReview: @PostMapping("/api/song/{songId}/review")

updateReview: @PutMapping("/api/review/{reviewId}")

deleteReview: @DeleteMapping("/api/review/{reviewId}")

findAllReviewsForSong: @GetMapping("/api/song/{songId}/review")

# Rating
findAllRatings: @GetMapping("/api/rating")

findRatingById: @GetMapping("/api/rating/{id}")

findAllRatingsForReview: @GetMapping("/api/review/{reviewId}/rating")

createRating: @PostMapping("/api/review/{reviewId}/rating")

updateRating: @PutMapping("/api/rating/{ratingId}")

deleteRating: @DeleteMapping("/api/rating/{ratingId}")

# Comment

findAllComments: @GetMapping("/api/comment")

findCommentById: @GetMapping("/api/comment/{id}")

createComment: @PostMapping("/api/review/{reviewId}/comment")

updateComment: @PutMapping("/api/comment/{commentId}")

deleteComment: @DeleteMapping("/api/comment/{commentId}")

findAllCommentsForReview: @GetMapping("/api/review/{reviewId}/comment")