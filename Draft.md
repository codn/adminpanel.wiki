Your model must implement the following methods:
def form_attributes #should return a hash with the attribute and a the field that the form is going to use.
	{:author => "text_field", :title => "number_field"}
end

def name #should return the name of the model.
	"Libro"
end