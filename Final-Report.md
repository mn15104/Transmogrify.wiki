* **mn15104** 
* **jc15311**

#### Note: Our website's full functionality heavily relies on you being logged in. 

#### You can either 1) create your own account and then log in, or 2) use the following information to log in:

##### Email: 'minnigayuen@hotmail.co.uk'

##### Password: 'm'

#### ---------------------------------------------------------------------------------------------------------------------------------

Our website is a social procedurally generated music platform that allows users to upload images which will be converted into music using the image as 'inspiration' for the created audio. These pairs of image and audio can then be shared with the website doubling as a social space.

### <u>HTML - A
* ##### 8 pages functional, using a vast range of elements and logically designed nested structures, as well as an robust underlying website structure between these pages.
* ##### Embedded html used heavily - we use our top and side navigation bar as a frame and load into an element content of our website, to avoid excessive repetition of html. This is also seen in viewing other user's profile page, where the chat-box as been embedded.
* ##### Inputs which allow for text, hidden password text, and file uploads ('login.html')
* ##### Forms used for account creation/login ('login.html')
* ##### Audio player elements used to control music which is loaded as an html file and embedded. ('explore.html')

### <u>CSS - A
* ##### Dynamic resizing for different resolutions put in place for most pages hopefully, using max & min width/heights. We frequently use a website resolution size checker to ensure consistent presentation.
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
* ##### Created a functioning audio player system handling alternating between pages/other audio players 
* ##### Created animated visuals on images, synchronized to audio beat. This 
* ##### Generated particle graphics inside canvas, where lines are rendered between close enough particles and coloured accordingly to their position.
* ##### External script function calling for controlling the audio player state (explore.js, audio_wave.js)
* ##### Using Ajax to send data e.g forms, image uploads, and data retrieval from server to fill page content 
* ##### Currently in progress RTC webcam-streaming set up
* ##### Using JS to do extensive image processing using the canvas element on the uploaded images to extract set of unique features (create.js)
* ##### Using JS to write a custom music creation algorithm used with the package WebAudioFont: (create.js)
     * ######   8 note motif, with the first 4 notes created from the colour of the images, and the next 4 based on the previous note intervals and harmonies, the extent to which is dictated by the symmetry of the image.
     * ######   A increasingly complex chord progression, which is created through a loop until it reaches an optimal progression that follows the harmony of the major pentatonic scale. This is all dictated by the colour and symmetry of the image, the key of the scale is based on the mood given by the image's average colour.
     * ###### The motif and top melody line then vary based on the given chord progression with intervals between these notes based on the range of colour seen in the image, so that the more the image varies, the more the notes vary.

### <u>PNG - A 
* ##### Extensive use of image processing using accurate pixel by pixel techniques to gain in depth colour information
* ##### Scaling images down to reduce computation time
* ##### Creative methods of colour binning to detect image symmetry
* ##### Use of in built filters to display images to users

### <u>SVG - A
* ##### Have used Inkscape to design an number of images notably the logo seen at the top of our website and in the create page
* ##### Used a variety of techniques including: grouping, transform, gradient fillers, mesh tools, object to path conversions, opacity gradients, use of multiple layering, bezier and shape tools and the use of union/difference to combine paths.
* ##### Also used techniques of blurring, node editing and bezier handles, line tapering and path effect editing to create an svg version of the mona lisa
* ##### Originally used the open source SVG information directly in the html document so that animation could alter the specific information in the vector image, although this was later removed when the style of the website changed (these can be found in the images folder)


### <u>SERVER - A

* ##### Using ExpressJS framework used due to its flexibility in backend design, control flow in middle ware, and a large supportive community.
* ##### Logical and well implemented backend using Express's middleware control flow to architect an MVP pattern. Routers created for each page; requests from the entry point are passed through the prior middleware functions of app.js towards these.
* ##### Proficient understanding and usage of asynchronous callbacks and query handling, with respect to debugging and well handled occurrences of multiple SQL queries per function whilst avoiding callback hell.
* ##### Numerous usages of HTTP/Ajax query handling w.r.t GET and POST requests, with consistently named JSON responses. I.e. handling uploading and sending image and audio data, creating accounts and logins, and updating profile information.
* ##### Authentication levels implemented for login and website visitors. This takes advantage of cookie sessions to verify a user is logged in, and forces redirecting if not. User logins are verified from comparison of database values, and all SQL queries are protected against SQL injections through preparing queries before running to force variables to act as inputs. SHA-512 salt and hashing is applied on all passwords created, storing only hashes and the corresponding salt in the user's data.
* ##### Cookies are used vastly to retain active user information and reduce request data required from the client side.
* ##### File uploads are handled using local storage to hold them, and retrieval data is stored in the database.
* ##### A web-socket based chat system has been designed and implemented using consistent message data between the back and frontend, involving an initial handshake procedure upon connection. A queue and client storage in the form of arrays, is used and maintained. Offline messages are also handled, as all messages are inserted into the chat database.

### <u>DATABASE - A

* ##### Coherent and logically designed SQLite database structure of 6 tables. A separate module file is used as a means of maintaining table organisation, reducing imports, and allowing straightforward modification of its structure. 
* ##### Well-versed understanding of optimal table structure/restraints for the job. Restraints such as unique, primary and foreign keys are used, whilst ensuring no redundant columns exist between tables. A core column shared between most tables is 'user_id' which allows for a straightforward lookup when many-to-one relations are unavailable between tables. 
* ##### All SQL columns are consistently formatted/named, and resemble JSON variables in both server and client messages to ensure coherent data throughout requests & responses.
* ##### Image and Audio upload table use foreign keys to each other to ensure a pair relationship between files. File uploads are detected using module 'formidable', and are stored locally. The retrieval data is inserted into the database.
* ##### Chat system is designed to be minimalistic as possible, consisting of two tables. The first table stores unique pairings of user ids if any previous messages exist, with a unique chat id being created for each new pairing. The second table stores all message data with an associated chat id, such that querying the chat id from two users can be used to query their message history.
* ##### During occurrences of complex/branching simultaneous SQL queries, synchronous modules 'async' and 'promises' are used to prevent busy SQL errors, and to reduce the complexity of callback process that would be required.


### <u>DYNAMIC PAGES - A

##### <u>Client-side loading:
* #####  Dynamic page content is performed through Ajax requests. Request data is used to invoke data retrieval from the server, using SQL to either send JSON data or file URLs. The client-side uses this to fill page contents as necessary. 
* ##### The above is seen during loading of all Audio and Image files; this has been made relatively inexpensive such that we are only required to pass the image URLs and audio variables needed to generate the corresponding sound, as opposed to sending whole files. 


##### <u>Server-side loading: 
* ##### Server side rendering is performed using EJS templates, due to its simplicity & resemblance to html, and its compatibility ExpressJS. This has been performed to the main content on the server.
* ##### User profile chat history is rendered on the server side, whilst any new messages after viewing a profile is sent via websockets and is client-side loaded into the chat.
* ##### All profile page information, such as the profile image and description, is rendered from the server upon the GET request.
* ##### Image and audio content loading to fill the main page content, and new content requested on scrolling down

Due to our website being a visual/auditory experience, we chose to forgo accessibility features unfortunately as they were not suitable for our website's intended purpose.








