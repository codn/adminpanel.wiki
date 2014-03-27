When inside your model, you have a gallery and need to order it define the method:

    def self.act_as_a_gallery?
      'postfiles' #this is your 'mount_images :postfiles' model
    end

In `postfile.rb` define

    def self.relation_field
      'post_id' #this is the parent model reference
    end

Add `act_as_a_gallery` and a database field named `position`. And you are ready to go!
