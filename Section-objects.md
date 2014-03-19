To create a section via the seeds, the section has the parameters:
* `:name => "name that'll be shown in the panel"`
* `:page => "page that will be agrouped into"`
* `:has_description => #boolean` true will show the WYSIWYG editor
* `:key => "key"` #name to query the database Section.find_by_key("key")
* `:has_image => #boolean` true will let you upload images on this
* `:page => "index"` #this is the page that this section will belong to, to group them in the panel.

You can seed sections with help of the [Section Task](https://github.com/joseramonc/adminpanel/wiki/Section-task)