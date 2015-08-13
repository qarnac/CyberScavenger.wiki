This page is created to summarize the structure of the project, which is organized in the following folders:
* The html folder contains html templates that are used to display pages for users. Each template retrieves information from the database via functions in corresponding files in the js folder and the php folder.
* The js folder contains JavaScript files that are used to dynamically change content of the pages.
* the php file contains php files which are used to exchange information with the database.

Here's the summary of files in the html folder:
* activityView.html - The popup box for a selected activity, with questions/answers and photo. Also has a button to edit the information (unlike for publicActivityView.html)
* createActivity.html - Where students add their activity to the hunt. Giving team members' names, answering questions, and uploading pictures
* createHunt.html - Where teachers create a new hunt. Setting title, date, student usernames and passwords, and questions.
* forgot_password_form.html - Form that is shown when the token is valid for resetting the password.
* header.html - The "CyberScavenger" header at the top of any page. Also loads the stylesheet, json2.js, and getConstants.js
* huntInformation.html - display title of a hunt, the student's username and password, when the assignment is due, and any activities created by the student
* index.html - The main page, used if the user isn't logged in.
* log_in_form.html - Used for logging in as a student or teacher
* newActivityControl.html - Used to add a new field trip area
* noHunt.html - Brief tutorial shown for the teacher if he or she haven't created a hunt yet.
* publicActivityView.html - The popup box for a selected activity, with questions/answers and photo
* teacher.html - The page that teachers see once logged in, allowing them to add new hunts
* user.html - The page that students see once logged in, allowing them to upload photos to a selected field trip.


Here's the summary of the files in the js folder:
 * activity.js - ?Used for students adding things to their hunts?, teachers adding feedback, editing the students' hunts, and uploading
 * createActivityMap.js	- Finds and sets all of the placemarks (and info) for a selected hunt.
 * createKML.js	- Unused
 * dragdrop.js	- Drag & drop functionality (where?), has global object "morc" with image info, which will be set in wscript, and used in upload.php
 * geocompress.js - Compresses data in the "morc" object, and finds the geolocation of the image
 * getConstants.js - turns constants.json into a global variable (called?), used by other js files (for?)
 * hunt.js - Used for making new hunts
 * jpegmeta.js - Library. Parses meta-data from jpeg files 
 * json2.js - Encoder and decoder (doing what?)
 * login.js - Used by index.php, for logging in. 
 * main.js - Common scripts. Gets a list of hunts, allows choosing a hunt, creates dom elements, searches arrays for specific elements, or for an element's sid.
 * mapFunctions.js - Initializes map, shows hunt boundaries, moves map, accepts new hunts, edit entries, converts coordinates
 * publicView.js - Called on page load. For non-logged-in users. Initializes map and table areas, has the login, search, and updates the table content
 * studentActivityList.js - Used for querying the server for a list of activities done by a student, and for creating a new activity.
 * wscript.js - Validates student activity submissions, processes activity selection, submits form+image data to server

Here's the summary of the files in the php folder:
* createHunt.php - Used to allow teachers to make a new hunt
* getActivity.php - ?
* getAllActivitiesFromHunt.php - Reads from database all of the activities from a selected hunt
* getAllHunts.php - Reads all the hunt data from the database
* getConstants.php - Gets+decodes the contents from constants.json
* getHunts.php - For a specified student or teacher, get all of the hunts in which they were involved.
* getStudentActivities.php - Gets from the database all activities that the logged-in user has submitted.
* getStudentForHunt.php - Reads from database all of the students from a selected hunt
* image.php - ?		
* login.php - Logs in	
* logout.php - Logs out
* removeActivity.php - Allows teachers to remove unappropriated student activities
* removeHunt.php - Allows teachers to remove hunts.
* reset.php - Get the token sent by e-mail and allows the teacher to update her or his password.
* teacher_upload.php - Updates the status of the activity (?)
* updateActivity.php - ?
* updateImage.php - Updates lat/lon and the google maps image
* updateHunt.php - Allows teachers to update informations about the Hunt
* updateHuntMap.php - Allows teachers to update the boundaries of the hunt
* user_upload.php - Takes JS data and updates database and images
* sendEmail.php - Send e-mail to the teacher if he or she clicks in the Forgot Password label and also generates token to be validated by the user.

