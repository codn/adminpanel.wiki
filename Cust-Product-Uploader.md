To add your own versions of the product images simply add a ProductUploader extending the default Adminpanel::ImageUploader and add your own versions of the image!

    class ProductUploader < Adminpanel::ImageUploader
        version :owl do 
            process :resize_to_fill => [300, 200]
        end
    end