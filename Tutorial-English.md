## PL/2 Tutorial
[[PL/2|pl2]] is a programming tutorial language with native language preprocessing support. See [international](https://github.com/palexisru/pl2_international) project for more.

### File structure
File is a simple text file (with **.pl2** extension)  

The program section begins from the **[[source|source meta]]** tag at first position of line, and ends with **/source** tag at first position of line.

**source** keyword have a attribute:    
mode: **mode**="&lt;type&gt;"  
where **_type_** are  
* **[[pl2|source meta pl2]]** - PL/2 source code  
* **[[text|source meta text]]** - text as a strings with system line breaks  
* **[[form|source meta form]]** - forms definition  
* **[[menu|source meta menu]]** - menu description  
* **[[table|source meta table]]** - table like data  
* **[[tree|source meta tree]]** - data with hierarhy  
* **[[html|source meta html]]** - HTML source  
* **[[sql|source meta sql]]** - SQL source instructions  
* **[[game|source meta game]]** - PL/2 script  

name: **name**="&lt;section_name&gt;"  
where **_section_name_** - indentifier for access to section text from source code

### PL/2 source format
Every structure [[indent|pl2 syntax indent]] have 4 space  
Continue operator to next line - 3 or more space from block start position

### Hallo world
/%...%/ - [[identifier comment|pl2 comment identifier]] start and end simbol  
// - to end of line comment  
/* ... \*/ - block [[comment|pl2 comment]]  
if [[keyword|pl2 keyword]] **program** used, code plase in **default.Default.Main()** static method 

    source mode="pl2" name="example2"
        using user.OS.IO; // using OS Console interface

        program /* static Main() method in Default class from default namespace */
           (String arguments[] /%execution time command line parameters%/ )
        {&
            Console.write_line("Hallo, world!");
        &}
    /source