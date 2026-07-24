## System Summary
_Descriptive summary of what the system is and what it does._

A global script that handles searching through the user's file system
***

## Connected Systems
_List of connecting/parent/subsystems._

**Connecting Systems:**
* [Asset Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Asset-Manager)

***

## Bugs
_List of known bugs. Be descriptive but keep it brief!_

* None
***

## Feature List / Breakdown of Features
_List of features and descriptions within system._

**Finding files:**
* Can be used to search a root folder for files of a specific name

**Finding directories:**
* Can be used to search a root folder for directories of a specific name

**File count:**
* Can be used to count how many files are within a directory

**Folder deletion:**
* Can delete a folder including everything in it

***

## Important Variables
_Name the most important variables, their type, and what their purpose is_

* **`filePath : String`** = The root file path that the file search will be confined to

## Important Functions
_Name of the most important functions, their parameters, and what they do._

* **`func find_file_by_name(targetFileName : String, currentDirectory : String) -> String`**: Recursively searches the file system to find and return the file path to a specified file

* **`func find_directory_by_name(targetDirectoryName : String, currentDirectory : String) -> String`**: Recursively searches the file system to find and return the file path to a specified directory

* **`func file_count_in_folder(folderName : String) -> int`**: Gets the amount of files within a folder

* **`func delete_folder(folderPath : String) -> void`**: Recursively deletes all files within a folder before deleting the folder

***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**
1. Change the filepath dynamically to allow for assets to be level-based

**Risks:**
* Risk 1
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* Note 1
    * Subnote 1
* Note 2