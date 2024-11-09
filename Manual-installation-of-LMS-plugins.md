To **manually** install an LMS plugin hosted on GitHub:

* Go to _LMS > Settings > Manage Plugins_ and **un**install the _currently installed_ version of the plugin, if applicable.

* Download the latest GitHub version of the plugin by clicking on the _green **Code** button_ and **download the zip** archive.

* Go to _LMS > Settings > Information_. Near the bottom of the page you'll find the paths for `Plugin Folders` and the `Preferences Folder`.<br>The `Plugins` folder you want for *manual* installation should be the in the `Preferences Folder` folder, i.e. the `Preferences Folder` path followed by `/Plugins`.<br>This folder path should also be listed under `Plugin Folders`.<br><br>*Examples* of LMS plugin folder paths for manual installation of plugins (no guarantees):
    * **piCorePlayer**: /usr/local/slimserver/Plugins
    * **macOS**: /Users/yourusername/Library/Application Support/Squeezebox/Plugins
    * **Windows**: C:\Program Files (x86)\Squeezebox\server\Plugins

* Extract the downloaded archive and move the folder (named after the plugin) to the correct LMS folder for plugins.

* Restart LMS.
<br><br><br>

## Manual uninstallation

* Delete the plugin from your local plugin folder (see installation).
* Restart LMS.
<br><br><br>

## Manual installation means no (automatic) updates

If you install a plugin manually, you'll have to update it yourself by manually uninstalling the old version and then installing the new one.<br>Manually installed plugins are not (automatically) updated by LMS.<br><br>