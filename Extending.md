You can extend the functionality of the extension by using the Magento override system. This allows you fine grained control of both the meta-data ("tagging") that is sent to Nosto, as well as the placement of the recommendation elements in the store.

## Modifying tagging

By modifying the tagging you can control what data is sent to Nosto. The tagging is meta-data from your store, that is collected by Nosto when users browse the pages.

Example 1:

If you wish to add/modify data in the tagging on the product page, then the easiest way to achieve this is to override the template file used to render the product tagging. You need to copy the template file from `app/design/frontend/base/default/template/nostotagging/product.phtml` to `app/design/frontend/THEME/default/template/nostotagging/product.phtml`. Then you can edit the copied file and add your modifications. Magento will automatically recognise the overridden file once the cache is cleared.

It is worth noticing, that by doing this you will NOT automatically get any updates to the tagging by updating the extension when new releases are published. This is because the update process does not touch the overridden (copied) files.

## Moving recommendations

## Disabling recommendations

Coming soon...