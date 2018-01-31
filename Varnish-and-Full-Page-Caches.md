If you use Varnish or another full-page cache mechanism, you must exclude certain Nosto blocks (hole punching).

## Magento Community Edition:

Magento CE does not ship with a built-in FPC mechanism and you **must** manually exclude two Nosto blocks. Failure to do so may result in sensitive information to leaked across browser sessions.

* [Cart Block](https://github.com/Nosto/nosto-magento/blob/3.5.1/app/design/frontend/base/default/layout/nostotagging.xml#L57)
* [Customer Block](https://github.com/Nosto/nosto-magento/blob/3.5.1/app/design/frontend/base/default/layout/nostotagging.xml#L62)

> **Note:** The plugin uses a feature called hashed cookie identifiers (HCID) to safeguard against the leakage of customer information on Nosto's end.

## Magento Enterprise Edition:

If you are using Magento EE's built-in FPC mechanism, you need not worry about hole punching as hole-punching rules are auto-configured.