#  HTML
* `GET`/ `StaticPagesController#root`

# API Endpoints
## Users
*  `GET /api/users` - returns the user information of displayed for header 
*  `POST /api/users` - sign up

## Session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## Course
* `GET /api/course` - get course to displayed in home page
* `GET /api/course/:courseId` - get the course information

## Reviews
 * `GET /api/reviews/:courseId` - get reviews for a course
 * `POST /api/reviews/:courseId` - post/ edit a review for a course