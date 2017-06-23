To Customize the files that are part of your template according to the parameters you gave via command line, you can add conditional expressions inside the files themselves.     
The conditional expression let you to include or exclude part of the file according to a specified condition, and to do this you can use the familiar conditional expressions like **#if**, **#else**, **#elseif**, **#endif**.   
Based of file type, these expressions could be placed inside a comment element or not, whose definition may vary.   
To give some examples, in .cs files the conditional expressions could be added directly inside the source file, this way:
    
    #if (IndividualB2CAuth)  
      services.AddAzureAdB2CBearerAuthentication();    
    #elseif (OrganizationalAuth)    
      services.AddAzureAdBearerAuthentication();     
    #endif  

In this example we see that if the symbol _IndividualB2CAuth_ is set to true, the **services.AddAzureAdB2CBearerAuthentication()** call will be added to the generated source,     
but if it's set to false, and _OrganizationalAuth_ is set to true, **services.AddAzureAdBearerAuthentication()** will be added.

To place this kind of expression inside otherkind of files could be needed a comment marker that defines the beginning of the expression. This is an example of a conditional expression inside a Razor .cshtml file.

    @*#if (IndividualB2CAuth)
      @inject IOptions<AzureAdB2COptions> AzureAdB2COptions
    #endif *@

The ending marker, in this case *@, is optional: if not present all the source row will be considered part of the expression, and not part of the template content.

Msbuild files are an exception, because in addition to the #if, #else, #elseif, #endif inside an xml type comment, a **Condition** expression could be added to an element, like in the sample below

    <TargetFramework Condition="'$(TargetFrameworkOverride)' == ''">netcoreapp2.0</TargetFramework>
    <TargetFramework Condition="'$(TargetFrameworkOverride)' != ''">TargetFrameworkOverride</TargetFramework>

In this sample one **<TargetFramework>** element will be added according to the value of the **TargetFrameworkOverride** symbol. This syntax is more clear and let you to use a single conditional expression to rule the inclusion of a whole block of content inside the template

    <ItemGroup Condition="'$(TargetFrameworkOverride)' == ''">
      <PackageReference Include="Microsoft.AspNetCore.All" Version="2.0.0-preview2-final" />
      <PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="2.0.0-preview2-final" PrivateAssets="All" Condition="'$(IndividualAuth)' == 'True'" />
      <PackageReference Include="Microsoft.VisualStudio.Web.CodeGeneration.Design" Version="2.0.0-preview2-final" PrivateAssets="All" Condition="'$(IndividualAuth)' == 'True'" />
    </ItemGroup>
In this sample we can see that if the **TargetFrameworkOverride** symbol is defined all the package references are added to the project file.

| Name     | Description   |
|----------|---------------|
| [JSON files](#JSON) | Common Json type files. |
| [XML files](#XML) | Common Xml and *tml type files. |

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
```
#if (IndividualB2CAuth)
    services.AddAzureAdB2CBearerAuthentication();
#elseif (OrganizationalAuth)
    services.AddAzureAdBearerAuthentication();
#endif
```

### Related
[Sample](https://github.com/dotnet/templating/blob/rel/vs2017/3-Preview3/template_feed/Microsoft.DotNet.Web.ProjectTemplates.2.0/content/WebApi-CSharp/Startup.cs)


## MSBuild comments

you can use both the xml comments syntax or add a condition expression to a xml element. This syntax could be used with these file types.    
**.\*proj, .\*proj.user", .msbuild, ,.targets, .props**    

```
<!--#if (IndividualLocalAuth && UseLocalDB) -->

<!--#endif -->
  <ItemGroup Condition=" '$(IndividualLocalAuth)' == 'True' AND '$(UseLocalDB)' != 'True' ">
    <None Update="Company.WebApplication1.db" CopyToOutputDirectory="PreserveNewest" />
  </ItemGroup>
```
[Sample](https://github.com/dotnet/templating/blob/rel/vs2017/3-Preview3/template_feed/Microsoft.DotNet.Web.ProjectTemplates.2.0/content/WebApi-CSharp/Company.WebApplication1.csproj)


## Hash Sign Line Comment

`not so clear`, it's used with **nginx.conf, robots.tx, .sh** files. `From the comments looks like is handled like No Comments`.


## C Block comments

the comment block starts with `/*` and ends with `*/`. Inside this block you can add your conditional expressions. This comment type is supported for **.css** and **.css.min** files.    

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
[Sample](https://github.com/dotnet/templating/blob/rel/vs2017/3-Preview3/template_feed/Microsoft.DotNet.Web.ProjectTemplates.2.0/content/StarterWeb-CSharp/wwwroot/css/site.css)


## Rem Line Comments

the comment block starts with `rem ` to the end of line and is supported with **.bat** and **.cmd** file types    


## Razor 

The comment block starts with `@*` and ends with `*@`. Inside this block you can add your conditional expressions. This comment type is supported for **.cshtml** files.    

```
@*#if (IndividualLocalAuth)
@using Microsoft.AspNetCore.Identity
#endif*@
```
[Sample](https://github.com/dotnet/templating/blob/rel/vs2017/3-Preview3/template_feed/Microsoft.DotNet.Web.ProjectTemplates.2.0/content/StarterWeb-CSharp/Views/Shared/_Layout.cshtml)
## Haml Line 

The comment block starts with `-#` to the end of the line. Inside this block you can add your conditional expressions. This comment type is supported for **.haml** files.    


## Jsx 

The comment block starts with `{/*` and ends with `*/}`. Inside this block you can add your conditional expressions. This comment type is supported for **.jsx and .tsx** files.
