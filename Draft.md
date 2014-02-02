Controller actions get overwritten in controller.

Your model must implement the following methods:

`form_attributes` should return an array of hashes with the attribute and the field that the form is going to use, in the order that you want them to use. ex:
        
```
[
    {:author => "text_field", :title => "number_field"}
]
```

`name` should return the name of the model, ex:
	`"Libro"`