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
    * `UserTestimonial` - Student review of the website  and trusted company
 * `Greeting` - Login info
    * `Greeting` - login logout show different icon
  * `Login` - Login form
  * `Signup` - Sign up form
  * `CourseIndex` - List of Courses
    * `CourseCard` - Container for course info
    * `CourseDetails` - Container for course details
* `/course/:courseId`
  * `CourseHeading` - Header for course, displays main info
  * `CourseInfo` - Container for course details
  * `CourseContentIndex` - List of course contents
    * `CourseContent` - Singe course content section
      * `VideoIndex` - List of videos for the course content
        * `Video` - Single video item, displays basic info
 * `Search` - search for course
    * `search_course_feed` - each course one the search page
    * `search_index` - after the search show page