Enpowi (Engineering with Power and Intelligence) Website Framework
Enpowi is organized into the following structure:
Enpowi is (for building websites) extremely simple, terse yet understandable, and full-stack reactive.

## Modules & Components
Anything the client would could access is of generally of modules and components.  There is probably a better naming convention that we should go with, but for the time being that is what we are using.

### What is a module?
A module is sort of a whole feature encapsulated into a single name, an entity, or thing.  If we are talking about a website where people can share ideas it could be a "forum".  It would be a folder located at the site root/modules/forum.  Further, if a forum needed base functionality, it could be in root/modules/forum/index.php (or .html).  It would be accessible via: my-awesome-website.com/#/forum, which would load root/modules/forum/index.php.

### What is a component?
A component is a part of a module.  If we are talking about a "forum" module, a component of that module could be a list of topics.  It would be located root/modules/forum/list_topics.php and would be accessible via: my-awesome-website.com/#/forum/list_topics

### Why modules and components?
Simple, we wanted to keep urls simple.  If you have a better solution or would like to see it made different, pull requests are welcomed.