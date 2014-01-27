Controller actions get overwritten in controller.

Your model must implement the following methods:

`form_attributes` should return a hash with the attribute and a the field that the form is going to use, ex:
        `{:author => "text_field", :title => "number_field"}`

`name` should return the name of the model, ex:
	`"Libro"`