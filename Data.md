# Class Data
Public Class

# Variables:  
**`public string dataName`**  
stores the name of the data.

**`public string data`**  
stores the data its self.

# Constructors:  
**`public Data()`**  
default constructor, sets dataName and data to ""

**`public Data(string valueName, string value)`**  
used to automatically setdata inside of object.  
sets dataName to valueName, sets data to value.

# Functions:

**`public string ToString()`**  
override of default toString()  
returns a string formatted in the same way as it looks infile.

**`public Tuple<string, string> ToTupleString()`**  
returns a Tuple in the format of `<dataName, data>`
