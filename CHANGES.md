## v1.8.1

* Fix potential issue with ignored slots when saving the backup set
* Internal changes
  * Minor code cleanup
  * Switch most dependencies to pkgmeta externals so they can be updated automatically

## v1.8.0

* Add support for WoW Forever
  * Auto-Equip Gear is enabled by default
  * Prompts to create a "Fishing" equipment set when starting Fishing Mode without one
  * Does not show the Remove Cosmetic Buff option
* Update TOC for 12.1.0/12.1.5
* Update Ace3 and LibDBIcon libraries
* Fix overlay edit mode window not honoring UI scale

## v1.7.2

* Fix macro buttons

## v1.7.1

* Fix TOC to also specify 11.2.7 support

## v1.7.0

* Update TOC for 12.0.0/12.0.1
* Update Ace libraries to ensure 12.0 compat
* Fix error opening settings to Fishing Mode category in 12.0
  * Known bug: After adjusting the overlay, the main settings page opens instead of the addon settings

## v1.6.6

* Update TOC for 11.2.0

## v1.6.5

* Update TOC for 11.1.5

## v1.6.4

* Update TOC for 11.1.0

## v1.6.3

* Update TOC for 11.0.7

## v1.6.2

* Fix error while attempting to start Fishing Mode when volume override is enabled
* Fix cosmetic buff not getting cleared

## v1.6.1

* Update TOC for 11.0.2
* Fix for various changes made to settings API

## v1.6.0

* Update TOC for 11.0.0
* Fix for 11.0.0 renaming CreateCheckBox to CreateCheckbox

## v1.5.4

* Update TOC for 10.2.0

## v1.5.3

* Added entry to new minimap addon container

## v1.5.2

* Added option to remove cosmetic fishing buff when done fishing

## v1.5.1

* Handle toggling fishing mode on/off when paused
* Display orange icon when paused
* Display version number in minimap icon tooltip

## v1.5.0

* Macros can now be configured and assigned to additional keys
  * To avoid clutter, bindings for these macros will not show in the overlay

## v1.4.1

* Fishing mode now automatically pauses when mounted
  * This can be disabled in the settings
* Messages are now displayed when pausing and resuming for clarity
