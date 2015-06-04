## ALPHA
Both the actual implementation of PoshBuild and this wiki page are in a phase of active pre-release development, and subject to breaking change.

## Introduction
XML documentation comments are a feature of C# and other .NET languages that allow structured documentation to be placed within or alongside source code. These comments are then parsed and merged into a single per-assembly XML file by the compiler (for example, the C# compiler). We call these "XmlDoc" files. PoshBuild is able to extract documentation and metadata from XmlDoc files when building MAML help files for PowerShell binary modules or snapins.

Other tools such as [Sandcastle](https://github.com/EWSoftware/SHFB) also make use of XmlDoc comments. The way PoshBuild uses and specializes XmlDoc comments is intended to play reasonably well with other tools.

## Writing XmlDoc comments for PoshBuild
Note: The following sections are very much a work in progress, and currently a rather terse reference only.

## PowerShell help items and their XmlDoc sources
PowerShell | XmlDoc
----- | -----
cmd synopsis | class `<summary>`
cmd description | class `<remarks>` (excludes child `<psnote>`)
cmd notes | each note is a `<psnote>` within class `<remarks>`
cmd examples | each example is a `<psexample>` within class `<example>`
cmd outputs | each output type is a class `<psoutput>`
cmd inputs | each input type is a class `<psinput>`
cmd related links | each related link is a class `<psrelated>`
param description | property `<summary>`
param globbing | property `<psparameter>`, `globbing` attribute

### `<psnote>`

* Must appear as children of class `<remarks>`
* May contain one `<title>` child, which must be the first child. Populates `<maml:title>`.
* The content of the class `<remarks>` not contained within `<psnote>` elements becomes the cmd description.

### `<psexample>`

* Must appear as children of class `<example>`
* Must contain `<code>` as the first child, which populates `<dev:code>`. Do not include `PS C:\>` or similar - this is automatically written to `<maml:introduction>`.
* Content after the `<code>` element forms the body of the example.
* Example titles are automatically generated and numbered in document order.

### `<psrelated>`

* Must appear at class level (eg, as a sibling of class `<summary>`)
* Content populates `<maml:linkText>`
* May have an `href' attribute which populates `<maml:uri>`

### `<psinput>`

* Must appear at class level (eg, as a sibling of class `<summary>`)
* Must have a `cref` attribute which references the input type being documented. Input types are always the element type of a pipepable parameter - for example, if a pipeable parameter is of type `System.String[]`, the `cref` attribute should be `System.String`.
* Content populates `<command:inputType>/<maml:description>`
* The generation of the `<maml:inputTypes>` section is driven by reflection of pipeable parameters. `<psinput>` XmlDoc elements for which there is no corresponding pipable parameter will be ignored.

### `<psoutput>`

* Must appear at class level (eg, as a sibling of class `<summary>`)
* Must have a `cref` attribute which references the output type being documented
* Content populates `<command:returnValue>/<maml:description>`
* The generation of the `<maml:returnValues>` section is driven by reflection of class `[OutputType]` attributes. `<psoutput>` XmlDoc elements for which there is no corresponding type defined by an `[OutputType]` attribute will be ignored.

### `<psparameter>`

* Used to define metadata which you might expect to be defined by a `[Parameter]` attribute, but is not.
* Must appear at property level (eg, as a sibling of a property `<summary>`)
* May contain a `globbing` attribute, value must be `true` or `false`, indicates that the parameter does or does not support globbing.
* May contain a `parametersetname` attribute, value must be the name of the parameter set in which context the other `<psparameter>` attributes apply (just like using `ParameterSetName` property of a `[Parameter]` attribute).
* More than one `<psparameter>` can be specified, with different `parametersetname` values.

## Content

The content of XmlDoc elements is processed as follows:

* White space is always normalized. To create distinct paragraphs, place each paragraph within a `<para>` element. To create blank lines, use empty `<para \>` elements.
* `<list>` elements are rendered quite nicely to plain text in a form inspired by Microsoft's own PowerShell cmdlet documentation. This has been developed against the list examples on the Sum method in this [Sandcastle test class](https://github.com/EWSoftware/SHFB/blob/master/TestCaseProject/TestClass.cs). Supporting list elements helps authors to write well-structured documentation that can also produce good output with other tools, such as Sandcastle.
* `<see>` elements are replaced with a pretty form of the code member referenced by the `cref` attribute. `cref` attributes have complex processing, see below.
* `<paramref>` and `<typenameref>` are replaced with the content of their `name` attribute.
* `<seealso>` elements are removed.
* All other elements are replaced with their inner text.

### `<see>`

* `cref` attributes have complex processing, see below. Note that the C# compiler recognises and attempts to resolve `cref` attributes on any element, not just `<see>` and `<seealso>` as might be expected. PoshBuild takes advantage of this with the `<psinput>` and `<psoutput>` elements.
