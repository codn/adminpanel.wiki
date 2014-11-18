To create a task you can use theh rake task to generate a section. The the first parameter is the name of the section, the second parameter is the name of the page and the third are the types of the section.

`bundle exec rake adminpanel:section[About Us, Mission, wysiwyg images]`

if no third parameter is supplided, its going to be a simple text field as default.

PD iTerm users: escape square brackets like:

`bundle exec rake adminpanel:section"[About Us, Mission, wysiwyg images]"`