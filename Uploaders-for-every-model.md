You can have an uploader for every model, for example, if your model has_many photos you can define your model photo like: 


     module Adminpanel
       class Photo < ActiveRecord::Base
         attr_accessible :modelname_id, :file

         mount_uploader :file, PhotoUploader
       end
     end

**NOTE:the uploader field has to be `file`**

Then just modify your `PhotoUploader` under app/uploaders/adminpanel/photo_uploader.rb

And in your model that has the photos, add: 

*  `mount_images :photos`
*   this:

     {
          "photos" => {
            "type" => "adminpanel_file_field", 
            "name" => "image"
          }
      },

in the `form_attributes`.

*  add `:photos_attributes` in `attr_accesible`