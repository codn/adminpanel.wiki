We'll take `Adminpanel::Post` as an example for this.

When you need to have the photos of the model with a gallery ordered you need to define the method in `post.rb`:

    def self.gallery_children
      'postfiles' #this is your 'mount_images :postfiles' model
    end

In `postfile.rb` define

    def self.relation_field
      'post_id' #this is the parent model reference
    end

Add `include Adminpanel::Galleryzation` to `postfile.rb` and a `integer` database field named `position`. And you are ready to go!
