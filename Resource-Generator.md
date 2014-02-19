To create a resource just run the resource command, with 

`rails g adminpanel:resource guitar description:wysiwyg price:float image:images release_date:datepicker`

of course, you can choose what parameters to send. The list of supported parameters is:

```
    field:wysiwyg
    field:float
    field:integer
    field:string
    field:datepicker
```
Also supports `belongs_to` asocciation as a value and `images` if you want a model with images, they will generate the association needed in your model.
``` 
    category:belongs_to #category is the name of the model, should be the name of your model.
    field:images #this will also generate the relationship needed
    product,categorization:has_many #this prepares the resource to a has_many products through categorizations, the model and the model through are spearated with a comma, 
#if no second parameter is passed, it'll guess a model to go through.
```
Note that the belongs_to also needs that the model that belongs to (in this case category) have the field "name" in the database.

`field` is the name of the field that you want in the database. This will make the migration, create the necessary files with the necessary information, after this you should migrate the database, and then you'd be able to acces "/adminpanel/yourmodel" and start creating objects