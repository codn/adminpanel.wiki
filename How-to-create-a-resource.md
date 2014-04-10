In order to have a resource for adminpanel you can use the [adminpanel:resource](https://github.com/joseramonc/adminpanel/wiki/Geneartor-adminpanel:resource), but if you don't want your model needs:

*  Be en `app/models/adminpanel/$model$.rb`

*  Database table be `adminpanel_models` #plural

*  The controller should be like:
```
module Adminpanel
	class GuitarsController < Adminpanel::ApplicationController
              #inherit rest actions from [inherited_resources](https://github.com/josevalim/inherited_resources).
	end
end
```

* Override `self.form_attributes`, returning an array of hashes, with the key as the database field and the value as another hash with options.

```
def self.form_attributes
[
    {
       'model_fieldname_in_db' => {
          :type => "form_type", 
          :label => "Name to be displayed in the form"
       }
    },
    #{:model2_fieldname_in_db => ...}
]
end
```
and overwrite `self.display_name` too, this should return a string with the name of the model that's going to be displayed
to get more help with types and extra values for `self.form_attributes` read the [form_attributes wiki](https://github.com/joseramonc/adminpanel/wiki/Description-self.form_attributes), `'type'` is a mandatory attributes, the rest attributes are set into the input generated.