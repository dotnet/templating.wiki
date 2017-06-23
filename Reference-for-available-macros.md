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
| [guid](#guid) | Create a new guid. |
| [now](#now) | Get the current date/time. |
| [random](#random) | Generate random int. |
| [regex](#regex) | Process a regular expression. |
| [switch](#switch) | Behaves like a C# `switch` statement. |

## Casing

Implementation class: [`CaseChangeMacro`](https://github.com/dotnet/templating/blob/rel/vs2017/3-Preview2/src/Microsoft.TemplateEngine.Orchestrator.RunnableProjects/Macros/CaseChangeMacro.cs)

#### Parameters
| Name     |Data Type| Description   |
|----------|------|---------------|
|source|string|Source of the data| 
|toLower|bool|Source value is lowercased if true, uppercase otherwise|

This macro converts a value lowercase or uppercase according to the configuration.     

### Samples
In this sample 4 symbols are defined:     
`createdate` has a constant value of 5001, and is applied to the template files, replacing every occurrance of "1234" with "5001".  
`ownername` is a parameter set via the host (cli command line of visual studio). It has a default value of "John Doe", that will be used if the no value is received from the host. The value will be used to replace "John Smith (a)".    
`nameUpper` and `nameLower` are due symbols that generate the uppprCase and lowerCase version of `ownerName` that are used to replace any instance of "John Smith (U)" and "John Smith (l)". 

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

#### Parameters
| Name     |Data Type| Description   |
|----------|------|---------------|
|source|string|Source of the data| 
|sourceVariableName|string|source of the data|
|defaultValue|string|fixed value if previous was not defined|
|fallbackVariableName|string|alternate source of data|

Behaves like the C# `??` operator.      

### Samples
In this sample 3 symbols are defined:    
`MessageYear` is a parameter set via the host (cli command line of visual studio).     
`ThisYear`: use the now generator to calculate the cuyrrent year.    
`YearReplacer`: ensures that any occurrance of "1234" is replaced with the value give via the host otherwise with the current year value.     
 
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

## Constant

Implementation class: [`ConstantMacro`](https://github.com/dotnet/templating/blob/rel/vs2017/3-Preview2/src/Microsoft.TemplateEngine.Orchestrator.RunnableProjects/Macros/ConstantMacro.cs)

#### Parameters
| Name     |Data Type| Description   |
|----------|------|---------------|
|value|string|constant value| 

Enables to use constant value in configuration.

### Samples
`myconstant` is a symbol that replaces "1234" with "5001"

```
"symbols":{
    "myconstant": {
    "type": "generated",
    "generator": "constant",
    "parameters": {
      "value":"5001"
    },
    "replaces":"1234"
  }
}
```
## Evaluate

Implementation class: [`EvaluateMacro`](https://github.com/dotnet/templating/blob/rel/vs2017/3-Preview2/src/Microsoft.TemplateEngine.Orchestrator.RunnableProjects/Macros/EvaluateMacro.cs)

#### Parameters
| Name     |Data Type| Description   |
|----------|------|---------------|
|value|string|expression to be evaluated| 

There is another type of symbols, the **computed** type symbols: they enable you to define expressions that will be evaluated during the processing of the templating, evaluting parameters and other symbols.

### Samples
In this sample IndividualAuth is true if the value of **auth**, another symbol defined in the template, is "IndividualB2C"

    "IndividualAuth": {
      "type": "computed",
      "value": "(auth == \"IndividualB2C\")"
    },

## Port

Implementation class: [`GeneratePortNumberMacro`](https://github.com/dotnet/templating/blob/rel/vs2017/3-Preview2/src/Microsoft.TemplateEngine.Orchestrator.RunnableProjects/Macros/GeneratePortNumberMacro.cs)

#### Parameters
| Name     |Data Type| Description   |
|----------|------|---------------|
|fallback|string|fallaback value| 

Enables you to get the port number for an available port on the machine.   
During evaluation looks for a valid free port number trying to create a socket, and in case of problems, returns the value defined in the **fallback** parameter.

### Samples
In this sample KestrelPortGenerated is a symbol that return the number of an available port or 5000.

```
"KestrelPortGenerated": {
  "type": "generated",
  "generator": "port"
  "parameters": {
    "fallback":"5000"
  }
},
```


## Guid

Implementation class: [`GuidMacro`](https://github.com/dotnet/templating/blob/rel/vs2017/3-Preview2/src/Microsoft.TemplateEngine.Orchestrator.RunnableProjects/Macros/GuidMacro.cs)

Enables you to create a formatted guid for a replacement. To configure the output format of the macro you can use the **format** parameter that accepts a value from **ndbpx** for lowercase output and **NDPBX** for uppercase output. Reference for format parameters for the guid is available at https://msdn.microsoft.com/en-us/library/97af8hh4(v=vs.110).aspx. `I need more infos about what happens when format is not defined`.

```
"guids": [
  "4BC5DF1F-B155-4A69-9719-0AB349B1ACB2"
],
"symbols":{
  "id01":{
    "type": "generated",
    "generator": "guid",
    "replaces": "myid01",
    "parameters": {
      "format":"N"
    }
  },
  "id02":{
    "type": "generated",
    "generator": "guid",
    "replaces": "myid02",
    "parameters": {
      "format":"D"
    }
  },
  "id03":{
    "type": "generated",
    "generator": "guid",
    "replaces": "myid03",
    "parameters": {
      "format":"B"
    }
  },
  "id04":{
    "type": "generated",
    "generator": "guid",
    "replaces": "myid04",
    "parameters": {
      "format":"P"
    }
  },
  "id05":{
    "type": "generated",
    "generator": "guid",
    "replaces": "myid05",
    "parameters": {
      "format":"X"
    }
  }
}
```

## Now

Implementation class: [`NowMacro`](https://github.com/dotnet/templating/blob/rel/vs2017/3-Preview2/src/Microsoft.TemplateEngine.Orchestrator.RunnableProjects/Macros/NowMacro.cs)

Enables you to create a symbol from the current date/time.     
To configure the output you can set the **format** parameter that accept valid DateTime.ToString() formats, and the **utc** parameter that let you define if you want the local time or the Utc time.
Reference for format parameters for the datetime is available at https://msdn.microsoft.com/en-us/library/zdtaw1bw(v=vs.110).aspx.

```
"symbols":{
  "createdate": {
    "type": "generated",
    "generator": "now",
    "parameters": {
    "format": "MM/dd/yyyy"
    },
    "replaces":"01/01/1999"
  }
}
```

## Random

Implementation class: [`RandomMacro`](https://github.com/dotnet/templating/blob/rel/vs2017/3-Preview2/src/Microsoft.TemplateEngine.Orchestrator.RunnableProjects/Macros/RandomMacro.cs)

Creates a random int in a specified range.    
To define this range you have to use the **low** and **high** parameters. The definition of this range is mandatory.

```
"symbols":{
  "myRandomNumber":{
    "type": "generated",
    "generator": "random",
    "parameters": {
    "low": 0,
    "high": 10000
    },
    "replaces": "4321"
  }
}
```
## Regex

Implementation class: [`RegexMacro`](https://github.com/dotnet/templating/blob/rel/vs2017/3-Preview2/src/Microsoft.TemplateEngine.Orchestrator.RunnableProjects/Macros/RegexMacro.cs)

Enables you to define a list of data manipulation steps according to regex expressions.     
To configure this macro you can use the **source** parameter that can use to define the data source, and the **steps** property, that is an list of the elaboration steps required.      
Each step inside this list is an object composed by two properties, **regex** that defines the regex pattern and **replacement** that defines the replacement operation to be applied.    
Reference for format parameters for the RegEx Replace is available at https://msdn.microsoft.com/en-us/library/xwewhkd1(v=vs.110).aspx.


## Switch

Implementation class: [`SwitchMacro`](https://github.com/dotnet/templating/blob/rel/vs2017/3-Preview2/src/Microsoft.TemplateEngine.Orchestrator.RunnableProjects/Macros/SwitchMacro.cs)

Enables you to define a set of conditions to be evaluted, and the value to return if this conditions is match.    
Optionally you can define the parameter **datatype** to define the type of the returned value (bool is the default), and **evaluator** to define a evaluation engine "C++" is the default. 
To define the possible conditions, you can define the property "cases", that is an list of object, each one representing a possibile condition. 
Each case is an object composed by two properties, **condition** and **value**: the first represent the condition to be evaluated, the second the value to return. 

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
The last symbol uses the coalesce macro to evalutate both the sources and return a value that will be applied to the template files: first looks if a parameter has been received from the host, and in case this value is used, otherwise the value returned from the port generator is applied. 
To apply this result to the files a replace pattern must be defined, through the **replaces** parameter. Every match of the value 5000 is replaced with the value of the KestrelPortReplacer symbol.