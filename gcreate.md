# Gcreate

`gcreate` is a tool that creates C header files and execution files. It's pretty simple, and it doesn't have a very complicated syntax either:

`gcreate [name] [author] [description] [date] [0|1]`

* `name` - The name of the file (do NOT add a `.c` or `.h` extension)
* `author` - Who authored the file. Default value is author.
* `description` - A short description of the file and its contents. Default value is description.
* `date` - The date this file was authored. When no input is given for the date, the date is automatically computed and is presented in the format of [month] [day] [year].
* `0 | 1` - When `0` is specified, the file is considered to be a C header file and no `main` function is generated in the file. When `1` is specified (or nothing is specified at all), then the file is considered to be a regular `.c`. The `main` function is generated inside this file. Default is to generate `main` function.

**NOTE**: IF YOU DO NOT WANT TO FILL IN ONE OF THE FIELDS, SPECIFY "" IN THE FIELD YOU DO NOT WANT TO FILL.

_Example_: `gcreate author1 "Generic Description" "" 1 # Generates a C header file with the default date`
