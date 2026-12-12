[Home](https://peter88213.github.io/novelibre-en/) > [nv_collection plugin](../) > Changelog

------------------------------------------------------------------------

## Changelog


### Version 5.9.0

The keyboard settings have been changed to prevent accidental movement of tree elements 
(the changes from version 5.7.0 have been reversed).

  - Moving tree elements via dragging-and-droppping while holding down the `Alt` key.

API: 5.63

Based on novelibre 5.68.0


### Version 5.8.6

- Fixed a bug where the file selection dialog does not work under Linux Mint (Cinnamon).

API: 5.63

Based on novelibre 5.66.9


### Version 5.8.5

- Rebuilt the plugin using the improved IndexCard from novelibre 5.66.8.

API: 5.63

Based on novelibre 5.66.8


### Version 5.8.4

- Resizing the collection manager window is now limited.

API: 5.63

Based on novelibre 5.65.1


### Version 5.8.3

- Using the novelibre 5.63+ help service.
- Refactored the code

API: 5.63

Based on novelibre 5.63.2


### Version 5.7.1

- Fixed a bug where changes are notified unintentionally 
  due to overly sensitive drag detection.
  
API: 5.50

Based on novelibre 5.61.1


### Version 5.7.0

- Changed keyboard settings to avoid `Alt`-mouseclick, which may be reserved by Linux desktops:
  - Moving tree elements via dragging-and-droppping without holding down the `Alt` key.

API: 5.50

Based on novelibre 5.60.0


### Version 5.6.1

- Mac keys: Replaced "Alt" with "Option".

API: 5.50

Based on novelibre 5.53.4


### Version 5.6.0

- Refactored the code for better maintainability.

API: 5.50

Based on novelibre 5.50.0


### Version 5.5.1

- Fixed a bug where the window shrinks a bit every time it is opened.

API: 5.36

Based on novelibre 5.37.0


### Version 5.5.0

- Improved support for dark mode. 

API: 5.36

Based on novelibre 5.36.0


### Version 5.4.0

- Fixed a bug where an unhandled exception is raised if the logo file is missing.
- Saving the position.
- Made the index card width fixed. 
- Added icons.
- Reformatted the code acc. to PEP-8.

API: 5.17

Based on novelibre 5.29.7 (5.30.0)


### Version 5.3.1

- Removed debugging code.
- Reformatted the code acc. to PEP-8.

API: 5.17

Based on novelibre 5.28.3


### Version 5.3.0

The file format has been upgraded to version 1.1.
*.nvcx* files created with *nv_collection* version 5.3+ 
cannot be read with older *nv_collection* versions.

- Fixed a regression from version 5.2.0 where trying to remove 
  a book from the collection raises an exception.
- Refactored the nvcx XML file reader.
    - The xml_open helper module is replaced by the NvcxOpener class
      that can be delegated at runtime.

API: 5.17

Based on novelibre 5.27.3


### Version 5.2.2

Refactored the code for better maintainability.

API: 5.17

Based on novelibre 5.27.2


### Version 5.2.1

- Refactored the code for better maintainability:
  Reintegrated the controller mixin class into the view class.

API: 5.17

Based on novelibre 5.26.1


### Version 5.1.4

- Prevent flickering when opening the window.

API: 5.17

Based on novelibre 5.24.3


### Version 5.1.3

- Fixed a bug where the window shrinks each time when opened.

API: 5.17

Based on novelibre 5.24.3


### Version 5.1.2

- Refactored the code for better performance.

API: 5.17

Based on novelibre 5.19.1

### Version 5.1.1

- Fix a bug where the collection is erroneously flagged modified when
aborting a command.
- Updated the messaging.
- Prevent the footer bars from shrinking when resizing the window.

API: 5.17

Based on novelibre 5.17.3

### Version 5.0.7

- Always asking before saving.
- Restoring the windows size of the last session.
- Refactor the code for better maintainability.
- Add missing German translations.

API: 5.0

Based on novelibre 5.0.26

### Version 4.3.4

- Change the window title.

Refactor the code for better maintainability:

- Move platform-specific modules to their own package.
- Replace global constants with class constants.
- Make the config file/path class constants.
- Link the source code to the new "apptk" GUI library.

Compatibility: novelibre 4.3 API

Based on novxlib 5.0.0
Based on apptk 2.2.0

### Version 4.3.3

Refactor:
- Separate keyboard settings and mouse operation settings.
- Put everything in the new platform_settings module.

Compatibility: novelibre 4.3 API

Based on novxlib 4.6.4

### Version 4.3.2

- Refactor event bindings.

Compatibility: novelibre 4.3 API

Based on novxlib 4.6.4

### Version 4.3.1

- Refactor platform detection.
- Refactor event bindings.

Compatibility: novelibre 4.3 API

Based on novxlib 4.6.4

### Version 4.3.0

- Provide shortcuts and key bindings for Mac OS.
- Update and move the standalone script.
- Automatically resize the setup window.

Compatibility: novelibre 4.3 API

Based on novxlib 4.6.4

### Version 4.2.5

- Refactor: Change import order for a quick start.

Compatibility: novelibre 4.3 API

Based on novxlib 4.6.3

### Version 4.2.4

- Rejecting malformed .nvcx files.

Compatibility: novelibre 4.3 API

Based on novxlib 4.6.3

### Version 4.2.3

- Use new routine for safe XML reading.
- Stripping illegal xml characters during post-processing.

Compatibility: novelibre 4.3 API

Based on novxlib 4.6.2

### Version 4.2.2

- Refactor for future Python versions.

Compatibility: novelibre 4.3 API

Based on novxlib 4.5.9

### Version 4.2.1

- Update the wording.

Compatibility: novelibre 4.3 API

Based on novxlib 4.4.0

### Version 4.2.0

- Provide context sensitive help via menu and F1 key.

Compatibility: novelibre 4.3 API

Based on novxlib 4.4.0

### Version 4.1.2

- Handle minimized window.

Compatibility: novelibre 4.3 API

Based on novxlib 4.4.0

### Version 4.1.1

- Refactor the code for future API update,
  making the prefs argument of the Plugin.install() method optional.

Compatibility: novelibre 4.3 API

Based on novxlib 4.1.0

### Version 4.1.0

- Refactor the code for better maintainability.

Compatibility: novelibre 4.3 API

Based on novxlib 4.1.0

### Version 4.0.1

- Make sure that changes aren't lost when closing the collection.
- Add a "File>Save" menu entry.
- Reset the status bar by clicking on it.

Compatibility: novelibre 4.1 API

### Version 3.0.1

- On Windows, do not assign the Ctrl Q shortcut. 


Based on novxlib 2.0.1
Compatibility: novelibre 3.0 API

### Version 3.0.0

- Refactor the code for v3.0 API.
- Enable the online help in German.

Compatibility: novelibre 3.0 API

Based on novxlib 2.0.0

### Version 2.1.0

Update for "novelibre".

Based on novxlib 1.1.0

### Version 2.0.0

Preparations for renaming the application:
- Refactor the code for v2.0 API.
- Change the installation directory in the setup script.

Compatibility: noveltree 2.0 API

Based on novxlib 1.1.0

### Version 1.2.0

- Re-structure the website; adjust links.


Based on novxlib 1.1.0
Compatibility: noveltree 1.8 API

### Version 1.1.1

- Switch the online help to https://peter88213.github.io/noveltree-help/.

Compatibility: noveltree 1.0 API

Based on novxlib 1.0.0

### Version 1.1.0

- Under Windows, exit the collection manager with Alt-F4 instead of Ctrl-Q.

Compatibility: noveltree 1.0 API

Based on novxlib 1.0.0

### Version 1.0.2

- Fix a bug where books without a description do not appear in the tree.

Compatibility: noveltree 1.0 API

Based on novxlib 1.0.0

### Version 1.0.1

- Fix the plugin API version constant.
- Update the build process.

Compatibility: noveltree 1.0 API

Based on novxlib 1.0.0

### Version 1.0.0

- Release under the GPLv3 license.

Compatibility: noveltree 1.0 API

Based on novxlib 1.0.0
