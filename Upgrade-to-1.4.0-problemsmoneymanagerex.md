* Ensure compatible database schema versions for all platforms. It seems desktop = 13, mobile = 7

## User eXperience
* If user has default language, instead of a system-like warning, consider using the LANG environment variable (Mac, Linux), and/or suggesting User set language in `View → Switch Application Language` menu
* When automatically upgrading sqlite on load, let users know where the backup was saved, in the popup notice
