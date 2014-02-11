To create a resource just run the resource command, with 

`rails g adminpanel:resource guitar description:wysiwyg price:float image:images release_date:datepicker`

of course, you can choose what parameters to send. The list of supported parameters is:

```
    field:wysiwyg
    field:float
    field:integer
    field:string
    field:images #this will also generate the relationship needed
    field:datepicker
    
```

where `field` is the name of the field that you want in the database. This will make the migration, create the necessary files with the necessary information, after this you should migrate the database, and then you'd be able to acces "/adminpanel/guitars" and start creating objects