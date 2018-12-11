You can prevent certain products for being indexed in Nosto. You must create a module that customizes the behavior of Nosto module. Please see [this article](https://github.com/Nosto/nosto-magento/wiki/Overriding-Product-Data) for overriding Nosto extension's behavior.

Please note that the ignoring certain products requires Nosto extension version > 3.5.0.  

In order to prevent Nosto for indexing products you must implement conditions when the products should not be indexed and return false from product data loaders. Full example on how to prevent indexing products, cart items and ordered items in certain category can be found [in this Gist](https://gist.github.com/hannunosto/265baffc9ddc19cedf6f6dbaa7483a5c).


