We'll take `Adminpanel::Post` as an example for this.

When you need to have the photos of the model with a gallery ordered you need to define the method in `post.rb`:

    def self.act_as_a_gallery?
      'postfiles' #this is your 'mount_images :postfiles' model
    end

In `postfile.rb` define

    def self.relation_field
      'post_id' #this is the parent model reference
    end

Add `act_as_a_gallery` to `postfile.rb` and a `integer` database field named `position`. And you are ready to go!
