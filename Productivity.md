# Developer productivity features

> TBC...

Here goes information on 
* Reading logging
* Getting information during development and debugging
  * SQL Statement retrieval for external tooling
  * Intellisense
  * Debug object information
* Using snippets, boilerplate templates
* Code generation (*maybe*)

## Templates, Snippets

As `Dapper.CQRS` involves some boilerplate files to be created, it could become handy just to predefine a template for some of them. Here are information and references to prepared template files for you to use when developing with this package

### General information on templates

Visual Studio stores default C# new item templates in this directory (in case you want to modify those):
```text
C:\Program Files (x86)\Microsoft Visual Studio\2019\<Flavor>\Common7\IDE\ItemTemplates\CSharp\Code\1033
```

Custom user templates are to be [prepared](https://docs.microsoft.com/en-us/visualstudio/ide/how-to-create-item-templates?view=vs-2019) in specific way as a ZIP file and placed in this path:

```text
%USERPROFILE%\Documents\Visual Studio 2019\Templates\ItemTemplates
```

### Provided templates
[Code repository](https://github.com/salixzs/Dapper.Cqrs/tree/main/FileTemplates) contain few predefined ZIP templates, which you can download and put in custom user template folder (see above). 
Suggestion is to add these ZIP files into new subfolder, so they are not shuffled into existing item templates:

![Template copy location](ItemTemplatesFolder.png)

After you do this way - [Visual Studio restart required] they should appear as available choice for "Add new item...".

![Visual Studio New Item](NewItemVS.png)

Location of templates - [REPO](https://github.com/salixzs/Dapper.Cqrs/tree/main/FileTemplates)

#### IQuery templates
There are three `IQuery` implementation templates provided:

##### Single record query
To be used when you are interested into getting one particular record from database (like record by ID). After creating file from template - change `DbPoco` object to actual object with necessary project/namespace references.

##### Multiple record query
To be used when you are interested into getting multiple records (list of records) from database, based on some filtering through passing filter parameter(s) to class. After creating file from template - change `DbPoco` object to actual object with necessary project/namespace references.

##### Add record query
To be used when you are interested into getting all records from concrete database table or view. This class does not expect any parameters, so constructor is omitted. After creating file from template - change `DbPoco` object to actual object with necessary project/namespace references.

#### ICommand template
There is only one `ICommand` implementation template currently.

#### XUnit templates

> TBC

### Modifying templates
In case your project needs something specific or you want to add some things in template to be available right away - you can modify these templates locally.

For this just open ZIP file and modify contents of *.CS file there. Then put modified file back to ZIP, restart VS and you will get your modified version.