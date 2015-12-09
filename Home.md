Welcome to the Koala wiki!

# API Reference
Given that Koala is designed to be as readable as possible, the api references are extremely easy. In essence it is just fill in the blank to create your own programmatic story.

##DataTypes

* File
* Image  - a single image datatype
* Images - a set of Image datatypes
* Video
* Videos

###variableName
variableName can be substituted with this, these, those, them, which will make a connection to the previously referenced object

##APIs
### Load the *DataType* found in *"path"*,
loads into the program the resource. Path should be enclosed in quotes

###Store this as *variableName*,
variable name should contain only letters an numbers, other characters may cause problems when interpreting the program.

###Print out *Property* of *variableName*,
prints out the property of a variable to the console.

###With *variableName*,
sets up a given variable with reference for the next sentence to execute.

###Get the *Values* which are: *Qualifier*,

###put *variableName* into a new *datatype*,
will create a new reference to a datatype with the previous values

###Save *variableName* to *"path"*,
writes the given variable to a file at the specified path



