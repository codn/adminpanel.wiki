Here's an example model that'll live in `app/models/adminpanel/$yourmodel$.rb`
```
module Adminpanel
    class Guitar < ActiveRecord::Base
        attr_accessible :desc_es, :desc_en, :images_attributes, :price
        has_many :images, :foreign_key => "foreign_key", :conditions => { :model => "guitar" }
		accepts_nested_attributes_for :images, :allow_destroy => true
        
        def self.form_attributes
            [
                {"desc_es" => {"type" => "wysiwyg_field", "name" => "desc_es", "label" => "desc_es", "placeholder" => "desc_es"}},
                {"desc_en" => {"type" => "wysiwyg_field", "name" => "desc_en", "label" => "desc_en", "placeholder" => "desc_en"}},
                {"price" => {"type" => "number_field", "name" => "price", "label" => "price", "placeholder" => "price"}},
                {"image" => {"type" => "adminpanel_file_field", "name" => "image"}},
            ]
        end

        def self.display_name
            "Guitar"
        end
    end
end
```
If you want an attribute that isn't going to be showable in the views like a password you can add `"show" => "false" in the attribute properties


You have to create the controller for this model too sadly, Here's a working example that'll give you the REST actions, the controller for your resources live in `app/controllers/adminpanel/$resource$sController`, the controller for the example is:
```
module Adminpanel
	class GuitarsController < Adminpanel::ApplicationController
	end
end
```
It inherit from [inherited_resources](https://github.com/josevalim/inherited_resources).

To make a resource work, you just need to overwrite the static methods of `self.form_attributes`, this method should return a hash in the form of:
```
[
    :model_fieldname_in_db => {:type => "form_type", :name => "Name to be displayed in the form"},
    #{:model2_fieldname_in_db => ...}
]
```
and overwrite `self.display_name` too, this should return a string with the name of the model that's going to be displayed
to get more help with types of the form read the [form wiki](https://github.com/joseramonc/adminpanel/wiki/Form-types), `:type`, and `:name` are mandatory attributes, the rest attributes are set into the input generated.