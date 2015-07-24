# New releases

When doing new releases of the extension, you need to check the following:

1. The extension version number
	* Always change the version number when doing a new release
	* The version numbering follows the semantic versioning standard (http://semver.org/)
	* The version number is located in "app/code/community/Nosto/Tagging/etc/config.xml"
	* Always add a changelog entry in the README file for each new version
	* When creating the release package, you MUST use the exact same version number as in the config.xml file
2. Possible update scripts
	* If the changes to the extension require database changes, structural or content,
	then an update script must be created
	* Magento uses this script to do necessary changes when updating between versions
	* It is good practice to split content and structural changes to different files and folders
	* The content change script should be located in "code/community/Nosto/Tagging/data/tagging_setup/"
		* The name of the script file should follow the standard
		"data-upgrade-[old.version.number ]-[new.version.number].php"
	* The database structure change script should be located in "code/community/Nosto/Tagging/sql/tagging_setup/"
		* The name of the script file should follow the standard
		"upgrade-[old.version.number]-[new.version.number].php"

When these things are done, the new release package can be exported from a Magento installation backend at:
"System -> Magento Connect -> Package Extensions"