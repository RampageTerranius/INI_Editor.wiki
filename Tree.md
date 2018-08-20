# Class Tree
public class.  
handles storing data to do with each tree.

# Variables:
**`public string treeName`**  
stores the name of the tree.

**`public List<Data> tree`**  
used to store all the data from the tree.

# Constructors:
**`public Tree()`**  
default constructor.  
sets treeName to "", sets tree to new list of Data.

**`public Tree(string argTreeName)`**  
sets treeName to argTreeName value, sets tree to new list of Data.

# Functions:
**`new public string ToString()`**
Override of default ToString()  
returns the name of the tree, does not return any data to do with the tree.  
if returning data from the tree is required either use INI.GetValue() or TreeToString()

**`public string TreeToString()`**  
returns the entire trees data in the same format as would be infile.

**`public string[,] TreeToStringArray()`**  
returns a multidimensional string array storing all the data in the tree  
format is [data name, data value]