The form currently supports the following types only, pull requests are accepted:

* `"type" => "text_field"`
* `"type" => "adminpanel_file_field"` #this will only work with the Adminpanel::Image like in the [wiki example](https://github.com/joseramonc/adminpanel/wiki/Resources)
* `"type" => "wysiwyg_field"`
* `"type" => "radio_button_group"`
* `"type" => "check_box"`
* `"type" => "select"`
* `"type" => "number_field"`
* `"type" => "password_field"`
* `"type" => "text_area"`
* `"type" => "submit"`
* `"type" => "date_picker"`
* `"type" => "prepend_field"`
* `"type" => "append_field"`
* `"type" => "belongs_to", "model" => "Adminpanel::Category" #model is also required for type belongs_to`
* `"type" => "has_many", "model" => "Adminpanel::Category", "name" => "category_ids" #model is also required in has many`
