You can extend the functionality of the extension by using the Magento override system. This allows you fine grained control of both the meta-data ("tagging") that is sent to Nosto, as well as the placement of the recommendation elements in the store.

## Modifying data

Modifying what data is sent to Nosto is easiest done by overriding the block templates used to render the information in the store front. However, for product information this will not be enough. This is because Nosto will also use server-to-server API calls to update product information whenever a product is updated through the admin section of Magento.

### Overriding product data

We recommend creating a mini-extension for updating the product data that is sent to Nosto. This way, you can override the product model the extension uses as data source for both the tagging in the store front and the API calls. The extension requires only 3 files to work:

The main module file in `/app/etc/modules/My_Nosto.xml`

    <?xml version="1.0"?>
    <config>
        <modules>
            <My_Nosto>
                <active>true</active>
                <codePool>local</codePool>
                <depends>
                    <Nosto_Tagging/>
                </depends>
            </My_Nosto>
        </modules>
    </config>

The module config file in `/app/code/local/My/Nosto/etc/config.xml`

    <?xml version="1.0"?>
    <config>
        <modules>
            <My_Nosto>
                <version>0.0.1</version>
            </My_Nosto>
        </modules>
        <global>
            <models>
                <nosto_tagging>
                    <rewrite>
                        <meta_product>My_Nosto_Model_Meta_Product</meta_product>
                    </rewrite>
                </nosto_tagging>
            </models>
        </global>
    </config>

And the overridden product model file in `/app/code/local/My/Nosto/Model/Meta/Product.php`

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
    
            /*
             * Here you can modify any product property you need and it will
             * automatically be used both in the store front tagging and the
             * server-to-server API calls.
             *
             * Note that any new properties will not automatically be used.
             *
             * @see https://support.nosto.com/get-started/tagging-product-pages/
             */

            /*
             * Example 1
             *
             * Adding "tag2" and "tag3" properties.
             *
             * These properties are used to include more information about the
             * product that can in turn be used for more granular control in the
             * product recommendations.
             *
             * The format of "tag2" and "tag3" is an array containing string values.
             *
             * If you have a custom attribute (string value) stored in the Magento 
             * product model, it can be added to a tag field like this:
             *
             * $this->_tags['tag2'][] = $product->getData('my_custom_attribute');
             * 
             * Or by fetching the attribute text:
             * 
             * $this->_tags['tag2'][] = $product->getAttributeText('my_custom_attribute');
             * 
             * If you have values stored in a custom model that are linked to the 
             * product, you could do something like this:
             * 
             * $this->_tags['tag2'] = Mage::getModel('my_extension/model')->getProductAttributes($product);
             */
    //        $this->_tags['tag2'] = array('example1', 'example2');
    //        $this->_tags['tag3'] = array('example3');

            /*
             * Example 2
             *
             * Changing the product image URL.
             *
             * If you are, for example, using a 3rd party cloud storage for your
             * product images.
             *
             * The url must be absolute and includes the protocol (http or https).
             */
    //        $this->_imageUrl = 'http://example.com/p/example.jpg';
        }
    }

After this, you can modify the `Product.php` file according to your needs. Clearing the Magento cache will make the extension work.