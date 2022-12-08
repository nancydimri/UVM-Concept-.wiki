* UVM utils are primarily used to register the objection or component in the factory. 
* Require to use inside every class which is derived from uvm object and component.
* For objects we will use uvm_object_utils and uvm_component_utils. 
For including the field macros, we should use begin and end blocks inside the uvm utils.
  ## Utils
* `uvm_object_utils(present class name)-> function new have one argument only 
* `uvm_component_utils(present class name)-> function new have two arguments.  
## field macros 
* It operates on class properties and methods and provide automatic implementation for core methods like copy, print,clone etc.    

   `uvm_object_utils_begin(class_name)            
   `uvm_field_int(data1,UVM_DEFAULT);        
   `uvm_field_bit(data2,UVM_DEFAULT);       
   `uvm_object_utils_end        


### Agrument in macros 
* Accept at least two arguments.
1. ARG- that variable name 
2. FLAG-Set the operation way. 
### FLAGS 
* flags can have or value together.
* Then combination of flags decides the operation done on the data variable.

|FLAG|DESCRIPTION|
|:----|:------|
|UVM_ALL_ON | All operations are turned on|
|UVM_DEFAULT | Enables all operations and equivalent to UVM_ALL_ON|
|UVM_NOCOPY | Do not copy the given variable|
|UVM_NOCOMPARE | Do not compare the given variable|
|UVM_NOPRINT | Do not print the given variable|
|UVM_NOPACK | Do not pack or unpack the given variable|
|UVM_REFERENCE | Operate only on handles, i.e. for object types, do not do deep copy, etc|
### Control radix

Radix | Description|
-- | --|
UVM_BIN | Print/record the given variable in binary format|
UVM_DEC | Print/record the given variable in decimal format|
UVM_HEX | Print/record the given variable in hexadecimal format|
UVM_OCT | Print/record the given variable in octal format|
UVM_STRING | Print/record the given variable in string format|
UVM_TIME | Print/record the given variable in time format|

