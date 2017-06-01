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

## Modman

For development purposes the plugin can be installed directly from the GitHub repository by cloning the project and using Modman. 

1. Prior to proceeding, Magento must be configured to allow-symlinks. Symlinks can be enabled by navigating to System >> Configuration >> Developer and choosing "Allow Symlinks".

![allow-symlinks](https://cloud.githubusercontent.com/assets/327432/26669954/78bdf898-46b8-11e7-802f-f5563f6118e7.png)

2. Nosto for Magento uses Composer managed project. For the extension to work, it's dependencies needs to be installed by using Composer.

```
composer install
```

3. Once the dependencies are installed, the autoloader must be dumped. An explanation of autoloader dumping is outside the scope of this article.

```
composer dump-autoload --optimize
```

4. Once the autoloader has been dumped, the `lib` directory must be generated. This is done by using Pearify.

```
./vendor/bin/pearify process .
```

A scrolling wall of text will ensue and a `lib` directory will be generated.

5. Here are the steps to install Nosto's Magento extension via Modman:

1. Execute `modman init` to initialize Modman in your Magento installation root directory
2. To clone the this repo execute `modman clone git@github.com:Nosto/nosto-magento.git`, again in your Magento installation root directory. You will see some errors about dependencies. Those dependencies will be fixed in the next two steps.
3. To install the dependencies required by the extension navigate to `.modman/nosto-magento` and inside that directory run `composer install`
4. The final step is to fix the Modman symlinks. Navigate back your Magento installation root directory and run `modman repair`.

That's it! You should now have Nosto extension installed into your Magento. The sources and the repo are located under `.modman/nosto-magento` and you can use it as any other git repository.  