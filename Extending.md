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

After this you can modify the `Product.php` file according to your needs. Clearing the Magento cache will make the extension work.

### Overriding block templates

The block templates includes all the meta-data ("tagging") that is placed in your store, and sent to Nosto while your users are browsing the pages. The tagging is populated automatically, but if you wish to do some customisation it is easy to override these templates. 

This is done by simply copying the template file into your theme directory and editing it. Magento will know about the overridden file automatically after the cache is cleared.

Please note that the product tagging should be overridden as describe in the previous section. This is important because product data is also transferred to Nosto using an API and not only through the tagging. If you only override the block template, then Nosto will receive mixed information about the same products.

Example:

Overriding the logged in customer tagging.

Copy `/app/design/frontend/base/default/template/nostotagging/customer.phtml` to `/app/design/frontend/THEME/default/template/nostotagging/customer.phtml` and then edit the file.

## Moving recommendations

To move the default recommendation blocks on your site, you can define the new positions in your theme `local.xml` file located in your theme folder under `app/design/frontend/THEME/default/layout/local.xml`. If the file does not exists, just create it. Then define the rules inside the `<layout>` section.

Example:

Moving the topmost recommendation block on the category page to be positioned after the bottommost one.

    <catalog_category_default>
        <update handle="nosto_move_category_recommendations" />
    </catalog_category_default>
    <catalog_category_layered>
        <update handle="nosto_move_category_recommendations" />
    </catalog_category_layered>
    <nosto_move_category_recommendations>
        <reference name="content">
            <action method="unsetChild"><name>nosto.page.category1</name></action>
            <action method="insert">
                <blockName>nosto.page.category1</blockName>
                <siblingName>nosto.page.category2</siblingName>
                <after>1</after>
            </action>
        </reference>
    </nosto_move_category_recommendations>

## Removing recommendations

To remove the default recommendation blocks from being rendered by the extension, you can remove them from the layout. This is useful in case you wish to include the recommendations yourself in your theme, but want to keep the rest of the extension functionality.

To remove them from the layout, open the `local.xml` file located in your theme folder under `app/design/frontend/THEME/default/layout/local.xml`. If the file does not exists, just create it. Then add the following lines inside the `<layout>` section of the file. 

    <default>
        <reference name="content">
            <action method="unsetChild"><name>nosto.page.top</name></action>
            <action method="unsetChild"><name>nosto.column.left</name></action>
            <action method="unsetChild"><name>nosto.column.right</name></action>
            <action method="unsetChild"><name>nosto.page.footer</name></action>
        </reference>
    </default>
    <cms_index_index>
        <reference name="content">
            <action method="unsetChild"><name>nosto.page.home1</name></action>
            <action method="unsetChild"><name>nosto.page.home2</name></action>
            <action method="unsetChild"><name>nosto.page.home3</name></action>
            <action method="unsetChild"><name>nosto.page.home4</name></action>
        </reference>
    </cms_index_index>
    <checkout_cart_index>
        <reference name="content">
            <action method="unsetChild"><name>nosto.page.cart1</name></action>
            <action method="unsetChild"><name>nosto.page.cart2</name></action>
            <action method="unsetChild"><name>nosto.page.cart3</name></action>
        </reference>
    </checkout_cart_index>
    <catalog_product_view>
        <reference name="content">
            <action method="unsetChild"><name>nosto.page.product1</name></action>
            <action method="unsetChild"><name>nosto.page.product2</name></action>
            <action method="unsetChild"><name>nosto.page.product3</name></action>
        </reference>
    </catalog_product_view>
    <catalogsearch_result_index>
        <reference name="content">
            <action method="unsetChild"><name>nosto.page.search1</name></action>
            <action method="unsetChild"><name>nosto.page.search2</name></action>
        </reference>
    </catalogsearch_result_index>
    <catalog_category_default>
        <reference name="content">
            <action method="unsetChild"><name>nosto.page.category1</name></action>
            <action method="unsetChild"><name>nosto.page.category2</name></action>
        </reference>
    </catalog_category_default>
    <catalog_category_layered>
        <reference name="content">
            <action method="unsetChild"><name>nosto.page.category1</name></action>
            <action method="unsetChild"><name>nosto.page.category2</name></action>
        </reference>
    </catalog_category_layered>

Note that you can also just remove the blocks you want to, instead of removing all of them.