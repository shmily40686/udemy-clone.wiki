Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Home` - Landing page with course list and company info
    * `HomeSearchPanel` - The search panel on the home page
    * `UserTestimonial` - Student review of website
    * `TrustedCompany` - Companies that have endorsed website
  * `Login` - Login form
  * `Signup` - Sign up form
  * `CourseIndex` - List of Courses
    * `CourseCard` - Container for course info
    * `CourseDetails` - Container for course details
* `/course/:courseId`
  * `CourseSidebar` - Sidebar with course overview details
  * `CourseHeading` - Header for course, displays main info
  * `CourseDetails` - Container for course details
  * `CourseContentIndex` - List of course contents
    * `CourseContent` - Singe course content section
      * `VideoIndex` - List of videos for the course content
        * `Video` - Single video item, displays basic info
  * `VideoList` - List of VideosTiles with playable video
    * `VideoPlayer` - Playable video element
    * `VideoTile` - Video item in the video list