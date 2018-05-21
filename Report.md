**mn15104** 
**jc15311**


Our website is a social procedurally generated music platform that allows users to upload images which will be converted into music using the image as 'inspiration' for the created audio. These pairs of image and audio can then be shared with the website doubling as a social space.

**localhost:3000**    will simply take you to an (incomplete) introduction page, giving you the option to login/create account, or take you straight to the main page

**localhost:3000/sidepanel**   will take you to the main page

### <u>HTML - A
* ##### 5 pages reasonably functional, using a vast range of elements and logically designed nested structures, as well as an robust underlying website structure between these pages.
* ##### Embedded html used - we use our top and side navigation bar as a frame and load into an element content of our website, to avoid excessive repetition of html. ('sidepanel.html')
* ##### Inputs which allow for text, hidden password text, and file uploads ('login.html')
* ##### Forms used for account creation/login ('login.html')
* ##### Audio player elements used to control music which is loaded as an html file and embedded. ('explore.html')
* ##### Currently in-progress using video and canvas elements for webcam streaming. 

### <u>CSS - A
* ##### Dynamic resizing for different resolutions put in place for most pages hopefully, (in-progress) using max & min width/heights. We frequently use a website resolution size checker to ensure consistent presentation.
* ##### Essential CSS skills in selectors, i.e single & multiple element and class selectors and parent to child element selectors, and events such as hover and before & after.
* ##### Essential CSS skills in positioning and sizing, e.g 
     * ######   margins & paddings, centering, z-indexing, 
     * ######   various display types, e.g display flex and flex-flow:row wrap to create a fitted gallery with varying sized images.
* ##### A vast number of transition/transform animations implemented, e.g 
     * ######   translate, rotation and scaling;
     * ######   opacity, color and gradient transitions 
     * ######   3D transforms to create cube-rotations and image flipping (login.html & myprofile.html)
* ##### Strong, conservative color scheme in place, using gradients & image filters. 
* ##### Basic aesthetic properties such as borders, box shadows, border radius

### <u>JS - A
* ##### Jquery event invoked animations e.g fading, transitions, transforms and animated color gradients
* ##### Incorporating toggleClass() with CSS selectors to invoke animations or transitions
* ##### Loading and emptying embedded HTML pages upon new link clicked, using smooth page animated transitions
* ##### Created a functioning audio player system handling alternating between pages/other audio players (explore.js)
* ##### Created animated visuals on images, synchronized to audio beat.
* ##### External script function calling for controlling the audio player state (explore.js, audio_wave.js)
* ##### Using Ajax to send data e.g forms, image uploads, and data retrieval from server to fill page content (myprofile.js)
* ##### Currently in progress RTC webcam-streaming set up
* ##### Using JS to do extensive image processing using the canvas element on the uploaded images to extract set of unique features (create.js)
* ##### Using JS to write a custom music creation algorithm used with the package WebAudioFont. It creates an 8 note motif based on the symmetry and mood/colour of the image. By first choosing 4 notes from a scale, and then choosing the last 4 based on the intervals and harmony of the previous notes to a varying degree (based on image symmetry). This motif is played over an increasingly complex chord progression which is defined by the colour of the image, and contains only harmonic major intervals (It will iterate until such a chord progression is created). (create.js)

### <u>PNG - A 
* ##### Extensive use of image processing using accurate pixel by pixel techniques to gain in depth colour information
* ##### Scaling images down to reduce computation time
* ##### Creative methods of colour binning to detect image symmetry
* ##### Use of in built filters to display images to users

### <u>SVG - A
* ##### Have used Inkscape to design an number of images notably the logo seen at the top of our website and in the create page
* ##### Used a variety of techniques including: grouping, transform, gradient fillers, mesh tools, object to path conversions, opacity gradients, use of multiple layering, bezier and shape tools and the use of union/difference to combine paths.
* ##### Used blurring, node editing and bezier handles to create an svg version of a famous painting
* ##### Originally used the open source SVG information directly in the html document so that animation could alter the specific information in the vector image (seen in the images folder), although this was later removed when the stlye of the website changed

### <u>SERVER - B

* ##### ExpressJS framework used due to its flexibility in backend design, control flow in middle ware, and a large supportive community
* ##### Strong backend structure and middle ware control flow created using an MVP pattern. Connected routes and models created for necessary pages to stem from main server page.
* ##### Well-versed understanding and usage of asynchronous callbacks and query handling, with respect to correctly handling multiple SQL queries per function.
* ##### Responsive to Ajax queries with JSON data and error status responses.
* ##### Basic (in-progress) authentication levels implemented for login and website visitors, currently using simply a user information database check (this is not active in the current preliminary code). Will soon implement a more secure password validation system.
* ##### Using cookies to retain active user information and minimalise request data needed from the client side.
* ##### File upload/local storage and retrieval handling. 
* ##### Web-socket based chat system in progress.

### <u>DATABASE - A/B

* ##### Coherent and flexible SQLite database structure, currently with 6 tables utilising unique, primary and foreign keys, and non-repetitive columns between tables for a coherent relation. A core column shared between most tables is 'user_id' which allows for a straightforward lookup when many-to-one relations are unavailable between tables. (sql.model.js)
* ##### We aim for consistently formatted/named SQL columns to resemble JSON variables in server requests. 
* ##### Image upload table and Audio upload table using foreign keys to each other, to ensure a unique a pair relationship between files. Files are stored locally with file path inserted into the database.
* ##### Chat system designed and minimalistic; a relation consisting of each user id related to a table storing its previously created chat ids and other users ids as a unique key pair. The other user's id can be queried from the table to reveal a chat room id, which can be used to query a table of messages.

### <u>DYNAMIC PAGES - B

##### <u>Client-side loading:
* ##### Currently, almost all functioning dynamic page content is performed through ajax requests. Request data is read and data retrieval occurs from the server using SQL to either send JSON data or file urls. The client-side fills the page with the data as necessary. This involves:
     * ###### Audio and image file loading, using local storage file paths stored in SQL
     * ###### User profile data loading, using cookies

##### <u>Server-side loading: 
* ##### Not yet implemented, but planning to use both server-side and client-side rendering for all pages with EJS templates, due to its simplicity & resemblance to html, and its compatibility ExpressJS. We intend to render the main content on the server and use client-side rendering for other small events/requests on the page.
    * ###### Chat room history loading server side, new messages sent on client-side
    * ###### Image and audio content loading to fill the main page content, and new content requested on scrolling down
    * ###### Profile page rendering from server, other widgets to trigger chat/webcam occurring on client-side

















