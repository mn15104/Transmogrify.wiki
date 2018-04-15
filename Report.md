
### <u>HTML
* ##### 6 main pages created, using a vast range of elements and well designed nested structures, as well as a solid website structure in place between these pages.
* ##### Embedded html used - we use a single html page, our top and side navigation bar, as a frame and load into the pages of our website to avoid excessive repetition of html.
* ##### Inputs which allow for text, hidden password text, and file uploads
* ##### Forms used for account creation/login
* ##### Audio elements to play music
* ##### Currently in-progress using video and canvas elements for webcam streaming.

### <u>CSS
* ##### Dynamic resizing for different resolutions put in place for most pages (in-progress) using max & min width/heights.
* ##### Essential CSS skills in selectors, i.e single & multiple element and class selectors and parent to child element selectors, and events such as hover and before & after.
* ##### Essential CSS skills in optimal positioning and sizing, e.g 
     * ######   margins & paddings, centering, 
     * ######   various display types, e.g display flex and flex-flow:row wrap to create a fitted gallery with varying sized images.
* ##### A vast number of transition/transform animations implemented, e.g 
     * ######   translate, rotation and scaling;
     * ######   opacity, color and gradient transitions 
     * ######   3D transforms to create cube-rotations and image flipping
     * ######   complex transformations to create 
* ##### Attractive and conservative color scheme in place, using gradients, image filters, 
* ##### Basic aesthetic properties such as borders, box shadows, border radius

### <u>JS
* ##### Jquery event invoked animations e.g fading, transitions, transforms and animated color gradients
* ##### Using ToggleClass with CSS page to invoke animations or visibility
* ##### Loading and empty embedded HTML pages, using smooth page animated transitions between all links
* ##### External script function calling
* ##### Using Ajax to send data e.g forms, image uploads, and data retrieval from server to fill page content
* ##### Created a well functioning audio player system between multiple audio players.
* ##### Implemented image animated visuals to occur to sync to audio beat
* ##### Currently in progress RTC webcam-streaming

### <u>PNG

### <u>SVG

### <u>SERVER

* ##### ExpressJS framework used due to its flexibility in backend design, control flow in middle ware, and a large supportive community
* ##### Strong backend structure and middle ware control flow created using an MVP pattern. Connected routes and models created for (almost) every page to stem from main server page.
* ##### Well-versed knowledge and usage of asynchronous callbacks and query handling, with respect to correctly handling multiple SQL queries per function, and status responses.
* ##### Responsive to Ajax queries with stringified JSON objects
* ##### Basic (in-progress) authentication levels implemented for login and website visitors, currently using simply a user information database check. Will soon implement a more secure password validation system.
* ##### Using cookies to retain active user information, and minimalise request data from the client side required.
* ##### File upload and retrieval handling, through storing file in local storage and fetching/inserting data with location into SQL table
* ##### Web-socket based chat system in progress.
* ##### RTC webcam streaming system in progress.

### <u>DATABASE

* ##### Well structured and coherent SQLite database, currently with 6 tables utilising unique, primary and foreign keys, and non-repetitive columns between tables for a coherent relation. A core column shared between most tables is 'user_id' which allows for a straightforward lookup when many-to-one relations are unavailable between tables. 
* ##### Consistently formatted/named SQL columns to resemble JSON variables in server requests. 
* ##### Image upload table and Audio upload table using foreign keys to each other, to ensure a unique a pair relationship between files.
* ##### Chat system well designed and minimalistic; a relation consisting of each user id related to a table storing its previously created chat ids and other users ids as a unique key pair. The other user's id can be queried from the table to reveal a chat room id, which can be used to query a table of messages.


### <u>DYNAMIC PAGES

##### <u>Client-side loading:
* ##### Currently, almost all functioning dynamic page content is performed through ajax requests. Request data is read and data retrieval occurs from the server using SQL to either send JSON data or file urls. The client-side fills the page with the data as necessary. This involves:
     * ###### Audio and image file loading, using local storage file paths stored in SQL
     * ###### User profile data loading, using cookies

##### <u>Server-side loading:
* ##### Planning to use both server-side and client-side rendering for all pages with EJS templates, due to its simplicity & resemblance to html, and its compatibility ExpressJS. We intend to render the main content on the server and use client-side rendering for other small events/requests on the page.
    * ###### Chat room history loading server side, new messages sent on client-side
    * ###### Image and audio content loading to fill the main page content, and new content requested on scrolling down
    * ###### Profile page rendering from server, other widgets to trigger chat/webcam occurring on client-side

### <u>DEPTH





















