The preferred way of installing the extension is through the Magento Connect Manager. It can, however, also be installed as a local extension package or directly from the GitHub repository if needed.

For development purposes it is recommended to use the repository approach, as you can then easily keep track of any changes while having the extension installed in Magento.

## Uninstalling via Magento Connect

The preferred way of installing the extension is through Magento Connect.

* Open the Magento Connect Manager from your Magento backend, and click the connect link under the "Install New Extensions" section
* Search for the Nosto extension to find the Nosto extension page
* Click the "Install Now" button and copy the install link
* Go back to your Magento installation and paste the link into the text field under the "Install New Extensions" section and click "install"
* Wait for the the installation to finish and go back to the Magento admin

## Installing via a direct download (TGZ)

The extension package archive can be obtained from the projects [releases](https://github.com/Nosto/nosto-magento-extension/releases) page on GitHub.

> **Note:** do **NOT** download the "source code" as that will not include the needed dependencies for the extension, instead use the "Nosto_Tagging-x.x.x.tgz" archive.

### Using Magento Connect Manager

The extension can also be installed as a local package by uploading the extension package archive manually in the Magento Connect Manager.

### Using the command-line (CLI)

Once you have downloaded the TGZ file, use the `mage` CLI to install the package:

```
./mage install-file Nosto_Tagging-x.x.x.tgz
```

## Uninstalling via Modman

If you've installed the extension using Modman, it is recommended that you uninstall it via Modman.

```shell
modman undeploy nosto-magento
modman remove nosto-magento
```