In order to resize images to a desired width/height, you can use a built in Nosto re-sizer function.

1 - Make sure you have already overridden the product data, you can check the [instructions here](Overriding-Product-Data). <br>
2 - In the overridden product model file `app/code/local/My/Nosto/Model/Meta/Product.php` define the height and width you want. In case you want a square image, only the first parameter is required.
```php
<?php

/**
 * Overridden product meta data model.
 * This model is used as the data source when generating the tagging elements
 * on the product page, and when making server-to-server API calls to Nosto.
 */
class My_Nosto_Model_Meta_Product extends Nosto_Tagging_Model_Meta_Product
{
    /**
     * @inheritdoc
     */
    public function loadData(Mage_Catalog_Model_Product $product, Mage_Core_Model_Store $store = null)
    {
        parent::loadData($product, $store);

        $height = 300; 
        $width = 200;
        
        $image = (string)Mage::helper('catalog/image')
            ->init($product, 'thumbnail')
            ->resize($height, $width);
        
        $this->setImageUrl($image);

        return true;
    }
}

```

3 - Clear Magento cache.