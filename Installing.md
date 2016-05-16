The preferred way of installing the extension is through the Magento Connect Manager. It can, however, also be installed as a local extension package or directly from the GitHub repository if needed.

For development purposes it is recommended to use the repository approach, as you can then easily keep track of any changes while having the extension installed in Magento.

## Magento Connect

The preferred way of installing the extension is through Magento Connect.

* Open the Magento Connect Manager from your Magento backend, and click the connect link under the "Install New Extensions" section
* Search for the Nosto extension to find the Nosto extension page
* Click the "Install Now" button and copy the install link
* Go back to your Magento installation and paste the link into the text field under the "Install New Extensions" section and click "install"
* Wait for the the installation to finish and go back to the Magento admin

## Local

The extension can also be installed as a local package by uploading the extension package archive manually in the Magento Connect Manager, or by unpacking it directly into the Magento installation directory which will place the files and folders in the correct places.

The extension package archive can be obtained from the projects [releases](https://github.com/Nosto/nosto-magento-extension/releases) page on GitHub.

Note: do **NOT** download the "source code" as that will not include the needed dependencies for the extension, instead use the "Nosto_Tagging-x.x.x.tgz" archive.

## Repository + Modman

For development purposes the plugin can be installed directly from the GitHub repository by cloning the project to your server. For the extension to work, it's dependencies also need to be installed. For this, we recommend using [composer](https://getcomposer.org/), which is a dependency manager for PHP. By executing `composer install` in the root folder of the cloned extension, the dependencies will automatically be fetched and installed in a vendor folder relative to the extension root directory.

Having done this, you need to either copy or symlink the files and folders to the correct locations in Magento. In order to allow Magento to use symlinks, enable it from the Magento administration console by navigating to  System > Configuration > Advanced > Developer and enabling "Allow Symlinks".

We recommend using Modman for creating the symlinks and the plugin itself ships with a `modman` configuration file. Assuming you have Modman installed, follow the given steps to begin using the extension.

1. Execute `modman init` to initialize Modman in your Magento root directory
2. Execute `modman link /home/colin/modules/Nosto_Tagging` by replacing the sample path with the path where you checked out the repository.
3. Execute `modman deploy nosto-magento-extension` to set up the extension.

Symlinking the files allows you to keep the repository intact and makes it easier to commit & push changes.