To create a task you can use theh rake task to generate a section. The first parameter is the name of the page, the second is the name of the section, and the third is types of the section.


`bundle exec rake adminpanel:section[About Us, Mission, wysiwyg images]`

if no third parameter is supplided, its going to be a simple text field as default.

PD: remember to escape square brackets in iTerm like:

`bundle exec rake adminpanel:section"[About Us, Mission, wysiwyg images]"`