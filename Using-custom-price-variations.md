You can customise the prices shown in recommendations by using price variations. If your store has for example 10 % discount for all registered visitors you can create a price variation "USD_CLIENT". In order to send this custom price variation to Nosto you must create a mini extension (4 files) for you Magento store.

Please note that using custom price variations requires at least plug-in version 3.0.0-RC2.   

The following example assumes that you have USD as a base currency in your store and you are giving 10 % discount for all products for logged in users.

The main module file in `app/etc/modules/My_NostoVariation.xml`

```xml
<?xml version="1.0"?>
<config>
    <modules>
        <My_NostoVariation>
            <active>true</active>
            <codePool>local</codePool>
            <depends>
                <Nosto_Tagging/>
            </depends>
        </My_NostoVariation>
    </modules>
</config>
```

The module config file in `app/code/local/My/NostoVariation/etc/config.xml`

```xml
<?xml version="1.0"?>
<config>
    <modules>
        <My_NostoVariation>
            <version>0.1.0</version>
        </My_NostoVariation>
    </modules>
    <global>
        <blocks>
            <nosto_tagging>
                <rewrite>
                    <variation>My_NostoVariation_Block_Variation</variation>
                </rewrite>
            </nosto_tagging>
        </blocks>
        <models>
            <nosto_tagging>
                <rewrite>
                    <meta_product>My_NostoVariation_Model_Meta_Product</meta_product>
                </rewrite>
            </nosto_tagging>
        </models>
    </global>
</config>
```

Overridden meta product model `app/code/local/My/NostoVariation/Model/Meta/Product.php` 

```php
<?php
/**
 * Overridden product meta data model.
 * This model is used as the data source when generating the tagging elements
 * on the product page, and when making server-to-server API calls to Nosto.
 */
class My_NostoVariation_Model_Meta_Product extends Nosto_Tagging_Model_Meta_Product
{
    const CLIENT_DISCOUNT_MULTIPLIER = '0.9';

    /**
     * @inheritdoc
     */
    public function loadData(Mage_Catalog_Model_Product $product, Mage_Core_Model_Store $store = null)
    {
        parent::loadData($product, $store);

        $customVariation = Mage::getModel('nosto_tagging/meta_product_price_variation');
        $customVariation->setCurrency(
            new NostoCurrencyCode('USD')
        );
        $customVariation->setVariationId(My_NostoVariation_Block_Variation::CUSTOM_VARIATION_CLIENT);
        $customVariation->setPrice(
            new NostoPrice(
                $this->_price*$this->getDiscountMultiplier()
            )
        );
        $customVariation->setListPrice(
            new NostoPrice(
                $this->_listPrice*$this->getDiscountMultiplier()
            )
        );
        $customVariation->setAvailability(new NostoProductAvailability($this->getAvailability()));
        $this->addVariation($customVariation);
    }

    /**
     * Returns the multiplier for counting the discounted price
     * @return int
     */
    public function getDiscountMultiplier()
    {
        /*
         * For more complex catalog pricing rules you must determine
         * here the correct multiplier. In this example we are simply
         * returning a fixed multiplier
         */
        return self::CLIENT_DISCOUNT_MULTIPLIER;
    }
}
```

And the overridden variation block file in `app/code/local/My/NostoVariation/Block/Variation.php`

```php
<?php
/**
 * My NostoVariation price variation tagging block. Extends the
 * Nosto_Tagging_Block_Variation and overrides the getVariantId() method
 *
 * @category My
 * @package  NostoVariation
 * @author   Nosto Solutions Ltd <magento@nosto.com>
 */
class My_NostoVariation_Block_Variation extends Nosto_Tagging_Block_Variation
{
    const CUSTOM_VARIATION_CLIENT = 'USD_CLIENT';

    /**
     * Overridden getVariationId method
     * @return string
     */
    public function getVariationId()
    {
        /* @var Mage_Customer_Model_Session $customerSession */
        $customerSession = Mage::getSingleton('customer/session');
        if (!$customerSession->isLoggedIn()) {
            return parent::getVariationId();
        } else {
            return self::CUSTOM_VARIATION_CLIENT;
        }
    }
}
```

After the mini extension is implemented you can create a catalog pricing rule defining that all logged in users will have 10 % discount for all or certain products. Nosto will then serve recommendations with discounted prices for logged in users, in other words visitors using variation "USD_CLIENT".    