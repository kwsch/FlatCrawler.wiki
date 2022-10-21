# Introduction
FlatCrawler is a command line tool to assist in reverse engineering a binary FlatBuffer's undocumented/incomplete schema. FlatBuffer files can be navigated as if they were a Folder Hierarchy, with folders being array/object nodes, and individual children nodes being fields/entries within the parent node.

Notable commands:
* root
* up
* rf {index}
* rf {index} {type}
* oofd
* hex {offset}
* fewfs {index}
* n {index}
* t {index}
* analyze

By using the above commands, you should be able to figure out the majority of a FlatBuffer structure. Try interpreting fields as different types, and bounce around until the field data makes sense. If the goal is to completely document the structure, you may need to use the advanced commands (or even write your own code) to dig around and find objects that have non-default data at uncommon field indexes. For example, an array of 1000 objects may only have a couple with field 5 set, and not all objects will have 49 fields, usually 40 or so. But there may be one oddball hidden at index 922 that has a field at index 48, and you want to get a complete deserialization!

Use a notepad (virtual or physical paper notes) to define the fbs (FlatBuffer Schema) and verify the deserialization/json with flatc or equivalent object parse/output.

Play around with the commands until you get a good feel of parsing; if you're reversing a complex FlatBuffer, it is recommended to have a basic understanding of how FlatBuffer objects are serialized as bytes. Refer to the official whitepaper.

This project does not automatically parse and verify unknown FlatBuffer binaries. Certain types may be floats, or integers, or unions, or single type fake unions. It's up to the reverse-engineer to determine what field type best fits the data of a specific field/node, and verify the deserialized result.

### Type Codes
Generally, typecodes are interpreted as either C#-syntax typecode (ex: object[], int, byte, float) or signed-bitwidth-shorthand (ex: u32, s8). For recognized aliases, check GetTypeCode within the program's source code.

### Node Types
Navigation within the FlatBuffer binary object's tree has two types of nodes: Array and Object. 
* Arrays have a defined count of entries (objects or primitive structs).
* Objects have fields that can be inline primitive structs, or child objects.
* Union-Objects are boxed objects that contain a variable type child, with the shape: Field0-byte(boxed type),Field1-object/struct(Content).

## Any
```
open	opens a new flatbuffer file. if one is already open, use "quit" first
	- inputs: file absolute path on user's machine, with quotes to start & end the path.
quit	resets back to the startup state, ready to open a new file
rip	iterates through all files (and subfolder files) from the input folder and exports the potential schema analysis.
	- inputs: directory absolute path on user's machine, with quotes to start & end the path.
analyze	performs analysis on the current node and prints all node types possible including any child schema.
path	prints the current flatbuffer file path
clear	clears the console window output
print	prints the current node's info (vtable, etc)
	- alias: p, info
tree	re-prints the object tree with mostly condensed arrays, only showing to the current depth and no parent-sibling-children.
hex	dumps some hex at the requested raw hexadecimal offset within the opened flatbuffer file.
	- alias: h
dump	exports all commands entered since startup to a file next to the startup assembly (lines.txt)
load	imports and executes all commands entered from a previous session that was dumped (lines.txt)
n	change the node name. By default the node name will display as '???'
	- inputs: optional field index (int/hex); name (string)
	- outputs: the updated tree
t	change the object's type name. by default the node name will display as 'Object'. (only works on nodes of type Object or Object[])
	- inputs: optional field index (int/hex); type name (string)
	- outputs: the updated tree
```
## Navigation
```
root	navigates up to the root of the flatbuffer object, top of the hierarchy tree
up	navigates up one level of the hierarchy tree to the parent node
rf	reads the object or field at the specified index
	- inputs: entry/field index (int)
	- NOTE: if the entry/field is not yet interpreted, specify the type as the second argument (as described below).
	- NOTE: by default, all rf commands will (if successfully interpreted) call the "tree" command to print out the current hierarchy.
```
## ArrayNode
```
rf	attempts to interpret the specified object in the array as a certain type
	- inputs: field index (int); field type (typeName)
	- outputs: none besides the reinterpreted object tree (or an exception message, indicative that the field is not of the requested type
mfc	prints the max field count of all objects within the array, and the index within the array of the object that has the most non-default fields present.
au	analyzes all objects to determine what each union type-byte corresponds to.
eo	gets the absolute offset of an object (at index) within an array node.
	- inputs: entry index (int)
	- outputs: raw data offset (uint)
	- use case: see the raw object data by using the "hex" command with this offset result.
fewf	finds the first object index within the array that has data at the field index (not default value)
	- inputs: field index (int)
	- outputs: single object index
fowf	finds the first object index within the array that has data at the field index (not default value)
	- obsolete, use fewf (???)
	- inputs: field index (int)
	- outputs: single object index
fewfs	finds the first object index within the array that has data at the field index (not default value)
	- inputs: field index (int)
	- outputs: single object index
```
## FieldNode
```
oof	prints the offset of all fields relative to the vtable
oofd	prints the raw offset of all fields
rf	attempts to interpret the specified field of the object as a certain type
	- inputs: field index (int); field type (typeName)
	- outputs: none besides the reinterpreted object tree (or an exception message, indicative that the field is not of the requested type
of	gets the field index that resides at the input hex offset
	- inputs: raw offset (uint)
	- outputs: field index (int) or error message
ro	gets the absolute offset of the current object's reference at the input field.
	- inputs: field index (int)
	- outputs: raw data offset (uint) if the field index points to a new object.
	- use case: see the object vtable of a field by using the "hex" command with this offset result.
fo	gets the absolute offset of the current object's field
	- inputs: field index (int)
	- outputs: raw data offset (uint)
	- use case: see the raw data as a field has by using the "hex" command with this offset result.
```