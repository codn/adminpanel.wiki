To add sortable option to a model itself in the index of that model (to add sort option to the model files see [galleryzation concern](https://github.com/joseramonc/adminpanel/wiki/include-Adminpanel::Galleryzable)).

You need 2 things:

* Add `include Adminpanel::Sortable` concern in the model you want to make sortable.
* Add a `position`(integer) database attribute to that model.

After that, your model is going to come sorted every time when you search them and you'll have icons to update the position of the model in your view.