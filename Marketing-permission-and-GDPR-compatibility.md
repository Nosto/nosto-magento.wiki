![3.6.1](https://img.shields.io/badge/nosto-3.6.1-green.svg)

As of version [3.6.1](https://github.com/Nosto/nosto-magento/releases/tag/3.6.1) Nosto's Magento extension will be automatically adding `marketing_permission` field to the customer tagging and to the buyer ("customer") object in order confirmation. The marketing permission field tells Nosto whether the customer has given [GDPR](https://www.eugdpr.org/) compliant consent of receiving marketing via email or not.

By default Nosto's Magento extension uses Magento's newsletter subscription as a source of information for populating this field. In other words if a customer is also a newsletter subscriber `marketing_permission` field will be set to `true` and Nosto considers that the customer has given GDPR compliant marketing permission consent. If a customer is not a newsletter subscriber `marketing_permission` field will be set to `false` and Nosto considers that the customer has not given GDPR compliant marketing permission.

![create_new_customer_account_m](https://user-images.githubusercontent.com/2778820/38495735-5bbe2d76-3c03-11e8-8123-46d7263cef76.png)


If your store has a custom process for gathering marketing permissions or the default logic explained above doesn't fit for your store, you can extend Nosto's Magento extension and amend your logic to the extension. Please read more detailed instructions below.

# Adding custom marketing permission detection
In order to modify marketing permission detection you must create a small Magento module. Start by following the steps described in the wiki page [Overriding or extending functionalities](https://github.com/Nosto/nosto-magento/wiki/Overriding-or-extending-functionalities).

## Required files and configurations
##### 1. The main module file `app/etc/modules/My_Nosto.xml`
```xml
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
```

##### 2. The events config `app/code/My/Nosto/etc/events.xml`

```xml
<?xml version="1.0"?>
<config>
    <modules>
        <My_Nosto>
            <version>0.1.0</version>
        </My_Nosto>
    </modules>
    <global>
        <models>
            <nosto_tagging>
                <rewrite>
                    <meta_order_buyer>My_Nosto_Model_Meta_Order_Buyer</meta_order_buyer>
                </rewrite>
            </nosto_tagging>
        </models>
        <blocks>
            <nosto_tagging>
                <rewrite>
                    <customer>My_Nosto_Block_Customer</customer>
                </rewrite>
            </nosto_tagging>
        </blocks>
    </global>
</config>
```

##### 3. The customer block `app/code/local/My/Nosto/Block/Customer.php`

```php
<?php

    /**
     * Overridden customer block data.
     * This model is used as the data source when generating the tagging elements
     * on the customer page, and when making server-to-server API calls to Nosto.
     */
    class My_Nosto_Block_Customer extends Nosto_Tagging_Block_Customer
    {
        /**
         * @inheritdoc
         */
        public function getNostoCustomer()
        {
            $nostoCustomer = parent::getNostoCustomer();

            if ($nostoCustomer->getEmail()) {
                // Do your extra validation here
            }

            return $nostoCustomer;
        }
    }

```
##### 4. The buyer model `app/code/local/My/Nosto/Model/Meta/Order/Buyer.php`
```php
<?php

    /**
     * Overridden buyer meta data model.
     * This model is used as the data source when
     * making server-to-server API calls to Nosto.
     */
    class My_Nosto_Model_Meta_Order_Buyer extends Nosto_Tagging_Model_Meta_Order_Buyer
    {
        /**
         * @inheritdoc
         */
        public function loadData(Mage_Sales_Model_Order $order)
        {
            parent::loadData($order);

            if ($this->getEmail()) {
                // Do your extra validation here
            }

            return true;
        }
    }
```