To create a resource just run the resource command, with 

`rails g adminpanel:resource guitar description:wysiwyg price:float image:images release_date:datepicker`

This will make the migration, create the necessary files with the necessary information to be able to acces "/adminpanel/guitars" and start creating objects