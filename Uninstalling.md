There are multiple ways of uninstalling the extension and the correct method depends upon how the extension was installed.

### Uninstalling via the command-line (CLI)

In some cases, it may be possible to uninstall the extension using the `mage` CLI.

```
./mage uninstall community Nosto_Tagging
```

**Note::** Even though your package is installed, the Magento CLI might fail to be able to remove it, in which case you will see an error "uninstall: Package is not installed". In this case, you will need to manually remove the extension.

## Uninstalling via Modman

If you've installed the extension using Modman, it is recommended that you uninstall it via Modman.

```shell
modman undeploy nosto-magento
modman remove nosto-magento
```