The form currently supports the following types only, pull requests are accepted:

* `"type" => "text_field"`
* `"type" => "adminpanel_file_field"` #this works with a [gallery](https://github.com/joseramonc/adminpanel/wiki/Uploaders-for-every-model)
* `"type" => "file_field"`
* `"type" => "wysiwyg_field"`
* `"type" => "boolean"`
* `"type" => "number_field"`
* `"type" => "password_field"`
* `"type" => "text_area"`
* `"type" => "date_picker"`
* `"type" => "prepend_field"` #not yet implemented
* `"type" => "append_field"` #not yet implemented
* `"type" => "belongs_to", "model" => "Adminpanel::Category" #model is also required for type belongs_to`
* `"type" => "has_many", "model" => "Adminpanel::Category" #model is also required in has many`