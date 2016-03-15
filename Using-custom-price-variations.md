You can customise the prices shown in recommendations by using price variations. If your store has for example 10 % discount for all registered clients you can create for example a price variation "USD_CLIENT". In order to send this custom price variation to Nosto you must create a mini extension (3 files) for you Magento store.

Please note that using custom price variations requires at least plug-in version 3.0.0-RC2.   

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
    </global>
</config>
```

And the overridden variation block file in `app/code/local/My/Nosto/Model/Meta/Product.php`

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