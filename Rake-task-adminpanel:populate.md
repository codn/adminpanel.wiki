You can use `bundle exec rake adminpanel:populate[x, model, field:type field2:type2...]` to generate x records (x is an integer) of Adminpanel::Model whose attributes are of the type field:type...

supportes parameters for `type` are

* `nothing` or any of valid option. Ramdom lorem 1..6 words
* `name` Random name
* `category` Faker::Commerce.product_name
* `description` or `lorem` value will be a lorem ipsum between 60 and 80 words
* `number` value will be a number between 1 and 5000
* `url` generates a random url
* `lat` random latitude for google maps
* `lng` generates a longitude for google maps
* `lat_mid` random latitude in merida for google maps
* `lng_mid` generates a longitude in merida for google maps
* `id` will serach for a random `Adminpanel::Field` and assign model.field_id to it
* `email` will generate a valid email (don't match with name)
* `image` will force the insantiation of the image but without a file, you'll just have the records in the database.