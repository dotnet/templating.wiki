Inside the `.template.config file`, you can define custom symbol, that will be used inside the template files: some of these symbols defines parameters that you can input from command line, others are result of logical expressions applied to symbols, and others are generated using **Macros**.     
To use a Macro inside your .template.config you have to add the `"type": "generated"` to the symbol definition, and use the `"generator": ...` parameter to select the macro to use.    
This is a sample of definition of a symbol with a macro, the `port` Macro, that generates a random number for an http port.    

    "IISExpressPortGenerated": {    
      "type": "generated",    
      "generator": "port"   
    },   

Most of the macros need to be configured via parameters that let you select the source of the data and select among the options available.
This is a sample of a symbol that use the `now` Macro to replace a fixed year indication present in the source files with the current year.    

    "copyrightYear": {    
      "type": "generated",    
      "generator": "now",    
      "replaces": "1975",    
      "parameters": {    
        "format": "yyyy"   
      }   
     },   



There are several built in generators for computing parameter values. This page summarizes those.

| Name     | Description   |
|----------|---------------|
| [casing](#casing) | Enables changing the casing of a string. |
| [coalesce](#coalesce) | Behaves like the C# `??` operator. |
| [constant](#constant) | Constant value |
| [evaluate](#evaluate) | Evaluate a code expression (using C style syntax) |
| [port](#port) | Generate a port number that can be used by web projects. |
| [guid](#gui) | Create a new guid. |
| [now](#now) | Get the current date/time. |
| [random](#random) | Generate random int. |
| [regex](#regex) | Process a regular expression. |
| [switch](#switch) | Behaves like a C# `switch` statement. |

## Casing

Implementation class: [`CaseChangeMacro`](https://github.com/dotnet/templating/blob/rel/vs2017/3-Preview2/src/Microsoft.TemplateEngine.Orchestrator.RunnableProjects/Macros/CaseChangeMacro.cs)
   
This macro converts a value lowercase or uppercase according to the configuration.     
Accept as parameters **source** that you can use to define the source symbol of the data, and **toLower** to convert lowercase or uppercase the value.    

```
"symbols":{
    "createdate": {
      "type": "generated",
      "generator": "constant",
      "parameters": {
        "value":"5001"
      },
      "replaces":"1234"
    },

    "ownername":{
      "type": "parameter",
      "datatype":"text",
      "replaces": "John Smith (a)",
      "defaultValue": "John Doe"
    },

    "nameUpper":{
      "type": "generated",
      "generator": "casing",
      "parameters": {
        "source":"ownername",
        "toLower": false
      },
      "replaces":"John Smith (U)"
    },

    "nameLower":{
      "type": "generated",
      "generator": "casing",
      "parameters": {
        "source":"ownername",
        "toLower": true
      },
      "replaces":"John Smith (l)"
    }
}
```

## Coalesce

Implementation class: [`CoalesceMacro`](https://github.com/dotnet/templating/blob/rel/vs2017/3-Preview2/src/Microsoft.TemplateEngine.Orchestrator.RunnableProjects/Macros/CoalesceMacro.cs)

This macro lets you define multiple source for a value and returns the first not null value among the sources.      
Accepts as parameters **sourceVariableName** with whom you define the primary symbol source of the data.      
If this parameter is not defined or has no value, the macro looks for the **defaultValue**, where you can set a fixed value.      
As last chance you can use **fallbackVariableName** that let you to define another symbol name to use as source of data.

```
  "symbols":{
    "MessageYear":{
      "type": "parameter",
      "datatype":"int"
    },
    "ThisYear":{
      "type": "generated",
      "generator": "now",
      "parameters": {
        "format": "yyyy"
      }
    },
    "YearReplacer": {
      "type": "generated",
      "generator": "coalesce",
      "parameters": {
        "sourceVariableName": "MessageYear",
        "fallbackVariableName": "ThisYear"
      },
      "replaces": "1234"
    }
  }
```

Note: coalesce only works in `new3` currently.

**constant**: this macro lets you add a constant value that is defined using the **value** parameter.

**port**: this macros accepts no parameters end return a value valid as an Http port number. During evalutation looks for a valid and free port number trying to create a socket, and in case of problems, returns the value defined in the **fallback** parameter.

**guid**: this macro generates a new guid. To configure the output format of the macro you can use the **format** parameter that accepts a value from **ndbpx** for lowercase output and **NDPBX** for uppercase output. For more informations about different formats, looks to the documentation of the Guid.ToString() method. `I need more infos about what happens when format is not defined`.

**now**: this macro returns the actual datetime at the moment of the execution. To configure the output you can set the **format** parameter that accept valid DateTime.ToString() formats, and the **utc** parameter that let you define if you want the local time or the Utc time.

**random**: this macro returns a random value in a specified range. To define this range you have to use the **low** and **high** parameters. The definition of this range is mandatory.

**regex**: this macros lets you to define a list of data manipulation steps according to regex expressions. To configure this macro you can use the **source** parameter that can use to define the data source, and the **steps** property, that is an list of the elaboration steps required. Each step inside this list is an object composed by two properties, **regex** that defines the regex pattern and **replacement** that defines the replacement operation to be applied. If you need more infos about these parameters, look for the reference of the RegEx.Replace method.

**switch** : this macro lets you define a set of conditions to be evaluted, and the value to return if this conditions is match. Optionally you can define the parameter **datatype** to define the type of the returned value (bool is the default), and **evaluator** to define a evaluation engine "C++" is the default. To define the possible conditions, you can define the property "cases", that is an list of object, each one representing a possibile condition. Each case is an object composed by two properties, **condition** and **value**: the first represent the condition to be evaluated, the second the value to return. 

There is another type of symbols, the **computed** type symbols: they let you define expressions that will be evaluated during the processing of the templating, evaluting patameters and other symbols.
This is a sample of a computed symbol, where **auth** is another symbol defined in the template

    "IndividualAuth": {
      "type": "computed",
      "value": "(auth == \"IndividualB2C\")"
    },

`ProcessValueForm, what is that?`

computed, parameters and generated symbols can be chained together to form a handle more complex scenario: this is the sample showing how to configure the Kestrel Port inside a template:

    "KestrelPort": {
      "type": "parameter",
      "datatype": "integer",
      "description": "Port number to use to configure Kestrel in launchSettings.json."
    },
    "KestrelPortGenerated": {
      "type": "generated",
      "generator": "port"
    },
    "KestrelPortReplacer": {
      "type": "generated",
      "generator": "coalesce",
      "parameters": {
        "sourceVariableName": "KestrelPort",
        "fallbackVariableName": "KestrelPortGenerated"
      },
      "replaces": "5000"
    },

The first symbol defines a parameter that lets the user to input a specific value through the host (dotnet cli or visual studio), the second symbol defines a port generator returning a valid port number.  
The last symbol uses the coalesce macro to evalutate both the sources and return a value that will be applied to the template files: first looks if a parameter has been received from the host, and in case this value is used, otherwise the value returned from the port generator is applied. To apply this result to the files a replace pattern must be defined, through the **replaces** parameter. Every match of the value 5000 is replaced with the value of the KestrelPortReplacer symbol.