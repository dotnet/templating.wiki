Inside the .template.config file, you can define custom symbol, that will be used inside the template files: some of these symbols defines parameters that you can input from command line, others are result of logical expressions applied to other symbols, and others are generated using **Macros**.     
To use a Macro inside your .template.config you have to add the `"type": "generated"` to the symbol definition, and use the `"generator": ...` parameter to select the macro to use.    
This is a sample of definition of a symbol with a macro, the **port** Macro, that generates a random number for an http port.    

    "IISExpressPortGenerated": {    
      "type": "generated",    
      "generator": "port"   
    },   

Most of the macros need to be configured via paramters that let you select the source of the data and select among the options available for the macro.
This is a sample of a symbol that use the now Macro to replace a fixed year indication present in the source files with the current year.    

    "copyrightYear": {    
      "type": "generated",    
      "generator": "now",    
      "replaces": "1975",    
      "parameters": {    
        "format": "yyyy"   
      }   
     },   



Templating engine ships with a number of Macros that can be used inside your templates to make them more customizable.    
**casing**: this macro convert a value lowercase or uppercase according to the configuration. Accept as parameters **source** that you can use to define the source symbol of the data, and **toLower** to convert lowercase or uppercase the value.    

**coalesce**: this macro lets you define multiple source for a value and returns the first not null value among the sources. Accepts as parameters **sourceVariableName** with whom you define the primary symbol source of the data. If this parameter is not defined or has no value, the macro looks for the **defaultValue**, where you can set a fixed value. As last chance you can use **fallbackVariableName** that let you to define another symbol name to use as source of data.

**constant**: this macro lets you add a constant value that is defined using the **value** parameter.

**port**: this macros accepts no parameters end return a value valid as an Http port number. During evalutation looks for a valid and free port number trying to create a socket, and in case of problems, returns the value defined in the **fallback** parameter.

**guid**: this macro generates a new guid. To configure the output format of the macro you can use the **format** parameter that accepts a value from **ndbpx** for lowercase output and **NDPBX** for uppercase output. For more informations about different formats, looks to the documentation of the Guid.ToString() method. `I need more infos about what happens when format is not defined`.

**now**: this macro returns the actual datetime at the moment of the execution. To configure the output you can set the **format** parameter that accept valid DateTime.ToString() formats, and the **utc** parameter that let you define if you want the local time or the Utc time.

**random**: this macro returns a random value in a specified range. To define this range you have to use the **low** and **high** parameters. The definition of this range is mandatory.

