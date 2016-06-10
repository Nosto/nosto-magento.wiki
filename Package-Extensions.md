## Using Phing (recommended)
The recommended way of packaging the extension is by using [Phing](https://www.phing.info/). Phing uses [Magazine](https://github.com/mridang/magazine) to create the actual package ready for Magento Connect. Using Phing is super simple. Simply update your dependencies (`composer install`) and run following command in the extension's root directory.

```bash
./lib/bin/phing -verbose -Dversion=X.Y.Z
```   

The version parameter must match the version number you have in the `app/code/community/Nosto/Tagging/etc/config.xml` and in the `magazine.json`. 

## Using Magento Connect packaging functionality

New release packages of the extension are exported from a Magento installation backend. Navigate to `System -> Magento Connect -> Package Extensions` to open up the exporter.

Before going forward, please make sure you have the latest version of the extension installed in Magento, as it is the current installed version that will be exported. It is critical to check the Nosto SDK version separately, as it is a separate project added as a dependency to the extension. Also, make sure the `.env` file is not present in the SDK when doing the export, as it will then be included in the release package and everyone who installs it will use URLs and other variables configured in the environment file.

The following information should be entered in the package exporter:

* Package Info
    * Name
        * Enter: "Nosto_Tagging"
    * Channel
        * Enter: "community"
    * Supported releases
        * Choose: "1.5.0.0 & later"
    * Summary
        * Enter: "Personalization for Magento"
    * Description
        * Enter: "Increase your conversion rate and average order value by delivering your customers personalized product recommendations throughout their shopping journey."
    * License
        * Enter: "Open Software License (OSL)"
    * License URI
        * Enter: "http://opensource.org/licenses/osl-3.0.php"
* Release Info
    * Release Version
        * Enter the version number exactly as in the config.xml file (format x.x.x)
    * Release Stability
        * Choose: "Stable"
    * Notes
        * Enter a bullet list of changes that the new version introduces, basically the same as the changelog in the README file
* Authors
    * Name
        * Enter: "Nosto"
    * User
        * Enter: "nosto" (must be the same as the user that uploads the package to Magento Connect)
    * Email
        * Enter: "magento@nosto.com"
* Dependencies
    * PHP Version
        * Minimun
            * Enter: "5.2.0"
        * Maximum
            * Enter: "6.0.0"
    * Packages
        * Package
            * Enter: "Mage_Core_Modules"
        * Channel
            * Enter: "community"
        * Min
            * Enter: "1.6.0.0"
        * Max
            * Enter the newest supported version of Magento
        * Files
            * Leave empty
* Contents
    * Main module files
        * Target
            * Choose: "Magento community module file" 
        * Path
            * Enter: "Nosto" 
        * Type
            * Choose: "Recursive dir" 
        * Include
            * Leave empty 
        * Ignore
            * Leave empty
    * Layout files
        * Target
            * Choose: "Magento user interface" 
        * Path
            * Enter: "adminhtml/default/default/template/nostotagging" 
        * Type
            * Choose: "Recursive dir" 
        * Include
            * Leave empty 
        * Ignore
            * Leave empty 
    * Layout files
        * Target
            * Choose: "Magento user interface" 
        * Path
            * Enter: "adminhtml/default/default/layout/nostotagging.xml" 
        * Type
            * Choose: "File" 
        * Include
            * Leave empty 
        * Ignore
            * Leave empty 
    * Layout files
        * Target
            * Choose: "Magento user interface" 
        * Path
            * Enter: "frontend/base/default/template/nostotagging" 
        * Type
            * Choose: "Recursive dir" 
        * Include
            * Leave empty 
        * Ignore
            * Leave empty 
    * Layout files
        * Target
            * Choose: "Magento user interface" 
        * Path
            * Enter: "frontend/base/default/layout/nostotagging.xml" 
        * Type
            * Choose: "File" 
        * Include
            * Leave empty 
        * Ignore
            * Leave empty 
    * Global config
        * Target
            * Choose: "Magento global configuration" 
        * Path
            * Enter: "modules/Nosto_Tagging.xml" 
        * Type
            * Choose: "File" 
        * Include
            * Leave empty 
        * Ignore
            * Leave empty 
    * Nosto SDK
        * Target
            * Choose: "Magento PHP library file" 
        * Path
            * Enter: "nosto" 
        * Type
            * Choose: "Recursive dir" 
        * Include
            * Leave empty 
        * Ignore
            * Leave empty 
    * JavaScript files
        * Target
            * Choose: "Magento other" 
        * Path
            * Enter: "js/nosto" 
        * Type
            * Choose: "Recursive dir" 
        * Include
            * Leave empty 
        * Ignore
            * Leave empty 
* Load Local Package
    * Leave empty

After entering all the information, click "Save Data and Create Package". This will create a .tgz release package in the Magento installation, under `/var/connect/Nosto_Tagging-x.x.x.tgz`. This package can then be uploaded to Magento Connect to make the release available in the store.
Note: clicking "Save Data and Create Package" can sometimes cause an error to be shown, but you an ignore this and just click the button again and the package will be successfully created.

For more information on creating and maintaining Magento extensions, please refer to the official documentation at:
http://www.magentocommerce.com/magento-connect/create_your_extension/

See section [[Magento Connect Marketplace]] for guidelines on releasing the package to the Magento Connect store.