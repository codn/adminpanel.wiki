This concern is used to make the 'gallery' (or files) of a model orderable (you'll be able to order them when viewing a member [show action]).

We'll take `Adminpanel::Post` as an example implementation.

Given that your `Adminpanel::Post` alredy have `mount_images :postfiles` and you want your postfiles to be ordered you need to define this method in `adminpanel/post.rb`:

    def self.gallery_children
      'postfiles' #this is your 'mount_images :postfiles' model
    end

In `adminpanel/postfile.rb` define:

    def self.relation_field
      'post_id' #this is the parent model reference
    end

After that, you'll have to: 
* Add `include Adminpanel::Galleryzation` in `postfile.rb`
* Create `adminpanel/postfiles_controller.rb`
* Add a `position`(integer) database field. And you are ready to go!
