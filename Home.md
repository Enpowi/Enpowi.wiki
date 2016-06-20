Enpowi (Engineering with Power and Intelligence) Website Framework
Enpowi is organized into the following structure:
Enpowi is (for building websites) extremely simple, terse yet understandable, and full-stack reactive.

## Modules & Components
Anything the client would could access is of generally of modules and components.  There is probably a better naming convention that we should go with, but for the time being that is what we are using.

### What is a module?
A module is sort of a whole feature encapsulated into a single name, an entity, or thing.  If we are talking about a website where people can share ideas it could be a "forum".  It would be a folder located at the site `root/modules/forum`.  Further, if a forum needed base functionality, it could be in `root/modules/forum/index.php` (or `.html`).  It would be accessible via: `my-awesome-website.com/#/forum`, which would load `root/modules/forum/index.php`.

### What is a component?
A component is a part of a module.  If we are talking about a "forum" module, a component of that module could be a list of topics.  It would be located `root/modules/forum/list_topics.php` and would be accessible via: `my-awesome-website.com/#/forum/list_topics`

### Why modules and components?
Simple, we wanted to keep urls simple.  If you have a better solution or would like to see it made different, pull requests are welcomed.

### You expect me to just use modules and components?  Why if my website is really really complex?
Modules and components are client facing, meaning that they are directly accessible via a url.  However you organize further within those parameters are ultimately up to you.

## You use php?!?
Yes, for back-end coding, but the bulk of Enpowi is actually reactive (vue.js) javascript.  Currently it is only php that connects data to modules, but that may change with time.

### Why would you go and create yet another website building tool?
Partly to scratch an itch, but also because I saw vue.js, and fell in love with it's simplistic approach to building apps.  I then searched for a website framework that used it, and couldn't find one.  When it hit me that vue.js's approach to reactive programming could be done between the server and the client, and that I'd never seen that done, I felt like I had to see a proof of concept.  Upon completing a proof of concept, I was then contacted by several clients who needed what Enpowi offered, I pitched it amongst other frameworks (tiki, yii with add ons, drupal, and wordpress) and Enpowi won.