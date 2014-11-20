The command `rails generate adminpanel:gallery product` is going to create the files/migrations necessary for the gallery for `Adminpanel::Product`. After the command is run you'll have to:

*  Add the productfile to the form_field hash.

*  Add the relationship.

*  Add `:photofiles_attributes` to the whitelisted attributes