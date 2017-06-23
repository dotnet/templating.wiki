To Customize the files that are part of your template according to the parameters you gave via command line, you can add conditional expressions inside the files themselves.     
The conditional expression let you to include or exclude part of the file according to a specified condition, and to do this you can use the familiar conditional expressions like **#if**, **#else**, **#elseif**, **#endif**.   

To place this kind of expression inside otherkind of files could be needed a comment marker that defines the beginning of the expression. This is an example of a conditional expression inside a Razor .cshtml file.

    @*#if (IndividualB2CAuth)
      @inject IOptions<AzureAdB2COptions> AzureAdB2COptions
    #endif *@

The ending marker, in this case *@, is optional: if not present all the source row will be considered part of the expression, and not part of the template content.


| Name     | Description   |
|----------|---------------|
|[JSON files](#json) | Common Json type files. |
|[XML files](#xml) | Common Xml and *tml type files. |
|[Language files](#language)| Common Dotnet language source files.|
|[MSBuild files](#msbuild)| MSBuild project files.|
|[Linux files](#linux)| Common Linux files.|
|[Css files](#css)| Css Files.|
|[Command files](#command)| Windows command Files.|
|[Razor Views](#razor)| Razor View files.|
|[Haml Files](#haml)| Haml files.|
|[JSX Files](#jsx)| Jsx and Tsx files.|

## JSON

the comment block starts with `//` to the end of the line. After this marker you can add the conditional epxressions.

#### File Extensions
`.json`, `.jsonld`, `.hjson`, `.json5`, `.geojson`, `.topojson`, `.bowerrc`, `.npmrc`, `.job`, `.postcssrc`, `.babelrc`, `.csslintrc`, `.eslintrc`, `.jade-lintrc`, `.pug-lintrc`, `.jshintrc`, `.stylelintrc`, `.yarnrc`.    

### Samples
In this sample the Instance is defined in two different ways according the value of `MultiOrgAuth` and `SingleOrgAuth` symbols, and `Domain` and `TenantID` are set only if `SingleOrgAuth` is set to true
```
//#if (MultiOrgAuth)
//    "Instance": "https:////login.microsoftonline.com/common",
//#elseif (SingleOrgAuth)
//    "Instance": "https:////login.microsoftonline.com/",
//    "Domain": "qualified.domain.name",
//    "TenantId": "22222222-2222-2222-2222-222222222222",
//#endif
```

### Related

## XML

#### File Extensions
`.*htm`, `.*html`, `.jsp`, `.asp`, `.aspx`, `.nuspec`, `.xslt`, `.xsd`, `.vsixmanifest`, `.vsct`, `.storyboard`, `.axml`, `.plist`, `.xib`, `.strings`, `.xml`, `.xaml`.  
#### Well known XML file names
`app.config`, `web.config`, `web.\*.config`, `packages.config'

the comment block starts with `<!--` and ends with `-->`. Inside this block you can add your conditional expressions.     

### Samples

description of first sample here
 
```
<!--#if (IndividualLocalAuth && UseLocalDB) -->
  <SomeXmlHere>true</SomeXmlHere>
<!--#endif -->
```
 
description of second sample here
```
<!--#if (IndividualLocalAuth && UseLocalDB)
  <SomeXmlHere>true</SomeXmlHere>
#endif -->
```
 
### Related
links to samples and other related items can go here


## Language

#### File Extensions
`.cs`, `.fs`,`.cpp`, `.h`, `.hpp`.

In these file types the expressions could be added without any comment element. 
   
### Samples
In this sample according to the value of the `IndividualB2CAuth` and `OrganizationalAuth` the appropriate service is added.
 
```
#if (IndividualB2CAuth)
    services.AddAzureAdB2CBearerAuthentication();
#elseif (OrganizationalAuth)
    services.AddAzureAdBearerAuthentication();
#endif
```

### Related
[Sample](https://github.com/dotnet/templating/blob/rel/vs2017/3-Preview3/template_feed/Microsoft.DotNet.Web.ProjectTemplates.2.0/content/WebApi-CSharp/Startup.cs)

## MSBuild 

#### File Extensions
`.*proj`, `.proj.user`, `.msbuild`, `.targets`, `.props`

Msbuild files in addition to the #if, #else, #elseif, #endif inside an xml type comment, a **Condition** expression could be added to an element.    
    
### Samples
In this sample one **<TargetFramework>** element will be added according to the value of the **TargetFrameworkOverride** symbol. This syntax is more clear and let you to use a single conditional expression to rule the inclusion of a whole block of content inside the template

```
<TargetFramework Condition="'$(TargetFrameworkOverride)' == ''">netcoreapp2.0</TargetFramework>
<TargetFramework Condition="'$(TargetFrameworkOverride)' != ''">TargetFrameworkOverride</TargetFramework>
```

In this sample we can see that if the **TargetFrameworkOverride** symbol is defined all the package references are added to the project file.

```
<ItemGroup Condition="'$(TargetFrameworkOverride)' == ''">
  <PackageReference Include="Microsoft.AspNetCore.All" Version="2.0.0-preview2-final" />
  <PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="2.0.0-preview2-final" PrivateAssets="All" Condition="'$(IndividualAuth)' == 'True'" />
  <PackageReference Include="Microsoft.VisualStudio.Web.CodeGeneration.Design" Version="2.0.0-preview2-final" PrivateAssets="All" Condition="'$(IndividualAuth)' == 'True'" />
</ItemGroup>
```


```
<!--#if (IndividualLocalAuth && UseLocalDB) -->

<!--#endif -->
  <ItemGroup Condition=" '$(IndividualLocalAuth)' == 'True' AND '$(UseLocalDB)' != 'True' ">
    <None Update="Company.WebApplication1.db" CopyToOutputDirectory="PreserveNewest" />
  </ItemGroup>
```

### Related
[Sample](https://github.com/dotnet/templating/blob/rel/vs2017/3-Preview3/template_feed/Microsoft.DotNet.Web.ProjectTemplates.2.0/content/WebApi-CSharp/Company.WebApplication1.csproj)

## Linux

#### File Extensions
`.sh`

#### Well known Linux file names
`nginx.conf`, `robots.txt`

`not so clear, From the comments looks like is handled like No Comments`.

### Samples

### Related

## CSS

#### File Extensions
`.css`, `.css.min`

the comment block starts with `/*` and ends with `*/`. Inside this block you can add your conditional expressions.

### Samples
In this sample, according to the value of the `IndividualLocalAuth` symbol, a few classes are added to the css file.
 
```
/*#if (IndividualLocalAuth)
/* buttons and links extension to use brackets: [ click me ] */
.btn-bracketed::before {
    display: inline-block;
    content: "[";
    padding-right: 0.5em;
}

.btn-bracketed::after {
    display: inline-block;
    content: "]";
    padding-left: 0.5em;
}

.dl-horizontal dt 
{
    white-space: normal;
}

#endif*/
```

### Related

[Sample](https://github.com/dotnet/templating/blob/rel/vs2017/3-Preview3/template_feed/Microsoft.DotNet.Web.ProjectTemplates.2.0/content/StarterWeb-CSharp/wwwroot/css/site.css)

## Command

#### File Extensions
`.bat`, `.cmd`

the comment block starts with `rem ` to the end of line 

### Samples

### Related    


## Razor 

#### File Extensions
`.cshtml`

The comment block starts with `@*` and ends with `*@`. Inside this block you can add your conditional expressions

### Samples
In this sample according to the value of the `IndividualLocalAuth` symbol, the using is added to an cshtml file.

@*#if (IndividualLocalAuth)
@using Microsoft.AspNetCore.Identity
#endif*@
```

### Related

[Sample](https://github.com/dotnet/templating/blob/rel/vs2017/3-Preview3/template_feed/Microsoft.DotNet.Web.ProjectTemplates.2.0/content/StarterWeb-CSharp/Views/Shared/_Layout.cshtml)

## Haml 

#### File Extensions
`.haml`

The comment block starts with `-#` to the end of the line. Inside this block you can add your conditional expressions. 

### Samples

### Related

## Jsx 

#### File Extensions
`.jsx `,`.tsx`

The comment block starts with `{/*` and ends with `*/}`. Inside this block you can add your conditional expressions. 

### Samples

### Related
