# Class Tree
public class.  
Primary class, use this when wanting to create/open ini files.

# Variables
**`private List<Tree> Data`**  
handles all internal data, trees and values in said trees.

**`private string fileLocation`**  
internal variable that stores the location of any ini that has been opened, used with Save() to automatically save back to opened files.

**`private string lastError`**  
used with LogError and GetLastError to log and show the last error reported.

**`private bool fileLoaded`**  
used to determine if a file has been loaded.  
uses Getter public bool FileLoaded for access.

**`private bool logErrorsToConsole`**
determines if program will check for a Console and print errors to the console.  
uses Getter and Setter public bool LogErrorsToConsole for access.

# Constructors
**`public INI()`**  
default constructor.  
sets all variables to default values using Clear()

**`public INI(string argFileLocation)`**  
sets all variables to default values using Clear() the loads a file into memory using given location.  
requires full path location.

**`public INI(string argFileLocation, string argFileName)`** 
sets all variables to default values using Clear() the loads a file into memory using given location.  
requires path to file and name of file.

# Functions
**`public bool Load(string argFileLocation)`**  
Searches for a file at given location and loads it into memory if it exists.  
Logs an error if unable to load file.

**`public bool Load(string argFileLocation, string argFileName)`**  
Searches for a file at given location and loads it into memory if it exists.  
Requires both folder location and file name.  
Logs an error if unable to load file.

**`public bool Save()`**  
Saves current data to any loaded file.  
Only works when file has been loaded.  
Logs an error if unable to save file.

**`public bool SaveTo(string argFileLocation)`**  
Saves current data to specified location, creates file if it does not already exist, overwrites file if it exists.  
Logs an error if unable to save file.

**`public bool SaveTo(string argFileLocation, string argFileName)`**  
Saves current data to specified location, creates file if it does not already exist, overwrites file if it exists.  
Requires both file location and file name.  
Logs an error if unable to save file.

**`public bool SaveAndClose()`**  
Saves any loaded file then wipes loaded data.  
Logs an error if unable to save file.  
Pushes to Save() followed by Close()


**`public bool TreeExists(string tree)`**  
Checks if the given tree exists.

**`public bool ValueExists(string tree, string value)`**  
Checks if the given value exists in the given tree.

**`public string GetValue(string tree, string value)`**  
Returns the data from given value in given tree as string.  
Logs an error if unable to find given tree or data.

**`public bool GetValueAsBool(string tree, string value)`**  
Returns the data from given value in given tree as a bool.  
Returns false if unable to parse.  
Logs an error if unable to find given tree, data or unable to parse data.

**`public int GetValueAsInt(string tree, string value)`**  
Returns the data from given value in given tree as a int.  
Returns 0  if unable to parse.  
Logs an error if unable to find given tree, data or unable to parse data.

**`public double GetValueAsDouble(string tree, string value)`**  
Returns the data from given value in given tree as a double.  
Returns 0.0 if unable to parse.  
Logs an error if unable to find given tree, data or unable to parse data.

**`public Tree GetTree(string tree)`**  
Returns a Tree with the given name.  
Returns null if no tree is found.  
Logs an error if unable to find given tree.

**`public List<Tree> GetAll()`**  
Returns entire tree list for the INI.

**`public bool AddValue(string treeName, string valueName, string value)`**  
Adds a new value with given data to the given tree, does not create tree if it does not exist.  
Logs an error if unable to find given tree.

**`public bool AddTree(string treeName)`**  
Adds a new tree to the INI using the given tree name.  
Logs an error if treeName is blank or if tree with same name already exists.

**`public bool AddTree(Tree argTree)`**  
Adds the given tree to the INI.  
Logs an error if treeName is blank, if tree with same name already exists or if argTree is null.

**`public bool EditValue(string treeName, string valueName, string newValue)`**  
Edits the data at the given value in the given tree, does not edit values name.  
Logs an error if unable to find given tree or given value.

**`public bool EditValue(string treeName, string valueName, string newValueName, string newValue)`**  
Edits the data at the given value in the given tree, also edits the values name.  
Logs an error if unable to find given tree, given value or if newValueName is blank.

**`public bool EditTree(string treeName, string newName)`** 
Replaces the name of the given tree with the new name.  
Logs an error if unable to find given tree.

**`public bool EditTree(string treeName, string newName, List<Data> tree)`**  
Replaces the name of the given tree with the new name and also replaces its tree data with the given tree data.  
Logs an error if unable to find given tree.
 
**`public bool EditTree(string treeName, List<Data> tree)`**  
Replaces the tree data from the given tree name with the given tree data.  
Logs an error if unable to find given tree.

**`private void Clear()`**  
Resets all variables and prepares the object for use.

**`public void Close()`**  
Resets all variables and prepares the object for use.

**`private bool ConsoleDetected()`**  
Determines if a Console is open or not.

**`private void LogError(string error)`**  
Puts the given string into lastError then attempts to print the error onto a Console if it exists.  
Used to log what the last error was.
 
**`public string GetLastError()`**  
Shows the last reported error.

**`override public string ToString()`**  
Override of default ToString() method.
Returns a string in the same format as the INI would be infile.

**`public List<string> ToStringArray()`**  
Returns the entire INI contents as a string list