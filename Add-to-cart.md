## Adding variations to cart

As of version 3.0.0 it's possible to add variations (SKUs) directly to cart from recommendations. In order to do this you must pass two arguments to the `Nosto.addSkuToCart` method. First argument is a javascript object containing the id of the configurable product and the variation, and the second one being the element where the product was added to the cart. If configurable product's id is 123 and the id of the variation is 124 the method call in recommendations template would look like this
```
Nosto.addSkuToCart({productId: '123', skuId: '124'}, this)
```
A common way to implement possibility to add variation directly to cart is to implement drop down of available variations for recommended products. The selected variation id is then picked up from the drop down and passed to the `Nosto.addSkuToCart` method. An example implementation can be found below.

```    
#if($product.skus.size() > 0)
  <div class="nosto-sku-select-wrapper">
    <label class="nosto-sku-select">
      <select onChange="document.getElementById('selected_sku').value = this.value">
          <option value="">Choose</option>
          #foreach($sku in $product.skus)
              <option value="$!sku.id">
              #foreach($attr in $sku.customFields)
                  $!attr.key: $!attr.value
              #end
              </option>
          #end
      </select>
    </label>
  </div>
  <button onclick="Nosto.addSkuToCart({productId: '$!product.productId', skuId: document.getElementById('selected_sku').value}, this);return false;" class="nosto-btn"><img src="$!props.display.buyButtonIcon.url" width="15" height="15"></button>
#end
```