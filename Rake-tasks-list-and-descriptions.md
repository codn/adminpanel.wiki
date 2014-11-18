The available rake tasks are 

`bundle exec rake`

* `adminpanel:populate` [populate wiki](https://github.com/joseramonc/adminpanel/wiki/Rake-task-adminpanel:populate)

* `adminpanel:section` [section wiki](https://github.com/joseramonc/adminpanel/wiki/Rake-task-adminpanel:section)

* `adminpanel:user` creates and displays password for admin@codn.com user to log in.

* `adminpanel:dump"[category]"` this will creates a `categories.yml` file, and it's going to output the command that would be needed to load it

*** Note: This is going to search for Adminpanel::Category model, you can change that model for the one you want to dump. ***

* `adminpnael:dump_sections` Creates/overwrite `db/seeds.rb` with your sections

* `adminpanel:dump_categories` Creates/overwrite `db/seeds.rb` with your categories