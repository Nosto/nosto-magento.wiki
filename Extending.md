## Modifying tagging

By modifying the "tagging" you can control what data is sent to Nosto. The "tagging" is meta-data from your store, that is collected by Nosto when users browse the pages. 

Example 1:

If you wish to add/modify data in the the tagging on the product page, then the easiest way to achieve this is to override the template file used to render the product tagging. You need to copy the template file from `app/design/frontend/base/default/template/nostotagging/product.phtml` to `app/design/frontend/THEME/default/template/nostotagging/product.phtml`. Then you can edit the copied file and add your modifications. Magento will automatically recognise the overridden file once the cache is cleared.

## Moving recommendations

Coming soon...