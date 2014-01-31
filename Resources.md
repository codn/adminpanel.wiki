Here's an example model that'll live in `app/models/adminpanel/$yourmodel$.rb`
```
module Adminpanel
	class Book < ActiveRecord::Base
		attr_accessible :author, :title, :images_attributes, :name, :description, :description_en

		has_many :images, :foreign_key => "foreign_key", :conditions => { :model => "Libro" }
		accepts_nested_attributes_for :images, :allow_destroy => true

		def self.form_attributes
			{
				:description => {:type => "wysiwyg_field", :name => "desc_es", :label => "spanish"},
				:description_en => {:type => "wysiwyg_field", :name => "desc_en", :label => "english"},
				:author => {:type => "text_field", :name => "Autor", :label => "Autor", :placeholder => "Escriba un autor" }, 
				:title => {:type => "text_field", :name => "Titulo"},
				:images_attributes => {:type => "adminpanel_file_field", :name => "Imagne"},
			}
		end

		def self.display_name
			"Libro"
		end
	end
end
```

You have to create the controller for this model too sadly, Here's a working example that'll give you the REST actions, the controller for your resources live in `app/controllers/adminpanel/$resource$sController`, the controller for the example is:
```
module Adminpanel
	class BooksController < Adminpanel::ApplicationController
	end
end
```
It inherit from [inherited_resources](https://github.com/josevalim/inherited_resources).

To make a resource work, you just need to overwrite the static methods of `self.form_attributes`, this method should return a hash in the form of:
```
{
    :model_fieldname_in_db => {:type => "form_type", :name => "Name to be displayed in the form"},
    #{:model2_fieldname_in_db => ...}
}
```
and overwrite `self.display_name` too, this should return the name of the model that's going to be displayed
to get more help with types of the form read the [form wiki](https://github.com/joseramonc/adminpanel/wiki/Form-types), `:type`, and `:name` are mandatory attributes, the rest attributes are set into the input generated.