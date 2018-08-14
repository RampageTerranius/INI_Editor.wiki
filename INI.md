# Class Tree
public class.  
Primary class, use this when wanting to create/open ini files.

# Variables
**private List<Tree> Data**  
handles all internal data, trees and values in said trees.

**private string fileLocation**  
internal variable that stores the location of any ini that has been opened, used with Save() to automatically save back to opened files.

**private string lastError**  
used with LogError and GetLastError to log and show the last error reported.

**private bool fileLoaded**  
used to determine if a file has been loaded.  
uses Getter public bool FileLoaded for access.

**private bool logErrorsToConsole**
determines if program will check for a Console and print errors to the console.  
uses Getter and Setter public bool LogErrorsToConsole for access.

# Constructors
**public INI()**  
default constructor.  
sets all variables to default values using Clear()

**public INI(string argFileLocation)**  
sets all variables to default values using Clear() the loads a file into memory using given location.  
requires full path location.

**public INI(string argFileLocation, string argFileName)** 
sets all variables to default values using Clear() the loads a file into memory using given location.  
requires path to file and name of file.

# Functions