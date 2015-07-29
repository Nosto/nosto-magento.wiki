To release a new version of the extension to the Magento Connect Marketplace, you do the following:

* Log in to [Magento Connect](https://www.magentocommerce.com/magento-connect/customer/account/login) 
* Click on "Developers" in the left-hand menu
* Under the "Manage Extensions" section you can find the extension, click "Edit"
* Click the "Versions" tab at the top of the page
* Click the "Add new version" button at the bottom of the page
* Fill in the details
    * Version Number
        * Enter exactly the same version number as in the extension you are releasing (config.xml file)
    * Version Stability
        * Choose: "Stable"
    * Release Notes Title
        * Enter: "Release Notes X.X.X" (replace X.X.X with real version number)
    * Release Notes
        * Copy the same release notes as in the extension README file for the version you are releasing
    * Show on Frontend
        * Choose: "Yes"
* Select the following versions under the "Community" section
    * 1.6 -> newest supported version (same as in extension package dependencies)
* Select the following versions under the "Enterprise" section
    * 1.11 -> newest supported version (check corresponding version to Community edition)
* Click the "Continue to upload" button
* Choose the .tgz release package you want to release and click "Upload and save"
