This concern is used to make the 'gallery' (or files) of an instantce orderable (you'll be able to order them when viewing a member [show action]).

We'll take `Adminpanel::Post` as an example implementation.

Given that your `Adminpanel::Post` alredy have `mount_images :postfiles` and you want your postfiles to be ordered you need to define this method in `adminpanel/post.rb`:

    def self.gallery_children
      'postfiles' #this is your 'mount_images :postfiles' model
    end

In `adminpanel/postfile.rb` define:
    
    belongs_to :post

    def self.relation_field
      'post_id' #this is the parent model reference
    end

    def self.display_name
      'postfiles'
    end

After that, you'll have to: 
* Create `adminpanel/postfiles_controller.rb`
* Add a `position`(integer) database field to `postfile.rb`.
* Add `include Adminpanel::SortableGallery` in `postfile.rb`
* Include Adminpanel::Base in `postifle.rb`

With this, you are free to call `@post.postfiles.ordered` and are going to be scoped by position
