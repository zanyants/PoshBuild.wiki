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
* `<see>` elements are replaced with a code member signature based on the `cref` attribute. See below for more information.
* `<paramref>` and `<typenameref>` are replaced with the content of their `name` attribute.
* `<seealso>` elements are removed.
* All other elements are replaced with their inner text.

### `<see>`
Note: See below for a table of pretty names.
* `<see>` elements are replaced with a code member signature based on the `cref` attribute.
* May contain a `psstyle` attribute that controls rendering. Valid values are as follows:
   * `PrettyOrScopeContextual` (the default)
      * Use the pretty name if there is one for the type, or the scope-contextual name. The scope-contextual name is the namespace-qualified name (like `Type.FullName`) on the fist use in the current scope, or the name without namespace qualification (like Type.Name) on subsequent uses in the current scope.
   * `Full`
      * Use the pretty name if there is one for the type, or the namespace-qualified name (like `Type.FullName`), regardless of previous use in the current scope.
   * `ForceFull`
      * Use the namespace-qualified name (like `Type.FullName`), even if a pretty name exists, and regardless of previous use in the current scope.
* The idea of a 'scope' is to help reduce the repetition of lengthy, full type names after the first use of the type, within a chunk of documentation that a user might read in isolation. It's best understood by seeing it in action. If a `<see>` element renders to an abbreviated name when you don't want it to, add a `psstyle` attribute with value `Full` or `ForceFull`.
* References to types that are cmdlets are rendered as `Verb-Noun`, taken from the [Cmdlet] attribute. Use `psstyle="ForceFull"` if you want the actual full type name. For example:

  `The <see cref="GetSomethingCommand"/> cmdlet does something.`

  will be rendered as:

  `The Get-Something cmdlet does something.`
* References to properties that are parameters of a cmdlet type are rendered as just the unqualified property name. Use `psstyle="ForceFull"` if you want the actual fully-qualified property name. For example:

  `Use the <see cref="GetSomethingCommand.Strict"/> parameter to enforce strictness.`

  will be rendered as:

  `Use the Strict parameter to enforce strictness.`

### Pretty Names

C# Type | Pretty Name
--- | ---
`bool` | `bool`
`byte` | `byte`
`sbyte` | `sbyte`
`char` | `char`
`int` | `int`
`decimal` | `decimal`
`double` | `double`
`float` | `single`
`void` | `void`
`string` | `string`
`System.Collections.Hashtable` | `hashtable`
`Int16` | `int16`
`Int64` | `long`
`UInt16` | `uint16`
`UInt32` | `uint32`
`UInt64` | `uint64`
`System.Text.RegularExpressions.Regex` | `Regex`
`System.Management.Automation.SwitchParameter` | `SwitchParameter`
`System.Management.Automation.Language.NullString` | `NullString`
`System.Management.Automation.ScriptBlock` | `ScriptBlock`
`System.Collections.IEnumerable` | `IEnumerable`
`System.Collections.Generic.IEnumerable<T>` | `IEnumerable[T]`
Other types in the `System` namespace | The unqualified type name

## Documentation from Base Classes

Some XmlDoc documentation for base classes of a cmdlet will be processed. The inheritance hierarchy at or below `Cmdlet` or `PSCmdlet` is not considered. The following documentation elements found on base classes are used:
* All relevant elements on `[Parameter]` properties
* `<psnote>` and `<psrelated>`

If a base type is not in the same assembly as the cmdlet type, PoshBuild will try to locate an XmlDoc file alongside the resolved assembly, named as the assembly file but with the extension changed to ".xml".

### `<psoverride>`

* A derived type may override certain documentation for a base type. At present this is limited to parameter descriptions. This feature allows derived-class-specific wording to be used. 
* Must appear at class level (eg, as a sibling of class `<summary>`).
* Must have a `cref` attribute that references the code element for which documentation is being overridden - typically a parameter property of a base class.
* Child elements provide the overriding documentation.

### `<psinclude>`

* Similar to the compiler-supported `<include>` element, but rather than specifying a file from which content should be copied, `<psinclude>` uses a `cref` attribute to specify the code member from which documentation content should be copied.
* Must have an explicit or implied `cref` attribute specifying the code member from which documentation content should be copied. If not explicitly specified, the `cref` attribute is implied according to the following rules:
   1. If the `<psinclude>` is within a `<psoverride>`, the `cref` from the `<psoverride>` element is used.
* Must have an explicit or implied `select` attribute which is an XPath 1.0 expression that selects the nodes to be copied. The XPath expression is applied to the compiled-generated XmlDoc file, and is relative to the `<member>` element corresponding to the `cref` attribute. The expression should evaluate to a nodeset. If not explicitly specified, the `select` attribute is implied/calculated according to the following rules:
   1. Must have an explicit or implied `tag` attribute, specifying the name of the child of the `<member>` from which content should be copied, for example `summary`. If not explicitly specified, the `tag` attribute is implied according to the following rules:
      1. If the `<psinclude>` is within a `<psoverride>`, the name of the ancestor which is a child of `<psoverride>` is used. In effect, this means that if you use `<psinclude>` within a `<psoverride>` without an explict `tag` attribute, documentation will be copied from the same tag as the one being overriden.
   2. May have a `span` attribute, corresponding to the `name` attribute of a `<span>` element demarking a section of content.

   When `tag` and `span` are specified or implied, the `select` expression is built as follows, where capitalised tokens are replaced with the corresponding specified or implied attribute value:

   `TAG/span[@name='SPAN']/node()`

   And likewise, when only `tag` is specified or implied:

   `TAG/node()`


**Example for `<psoverride>` and `<psinclude>` (shorthand C#):**

    public class MyBase : Cmdlet
    {
      [Parameter]
      public string[] Path { get; set; }

      /// <summary>
      /// Specifies the files.
      /// <span name="common">Unlike <see cref="Path"/>, the value of the <see cref="LiteralPath"/> parameter is used exactly as it is typed.
      /// No characters are interpreted as wildcards. If the path includes escape characters, enclose it in single
      /// quotation marks. Single quotation marks tell PowerShell not to interpret any characters as escape
      /// sequences.</span>
      /// </summary>
      [Parameter]
      public string[] LiteralPath { get; set; }

      // ...
    }

    /// <summary>
    /// The <see cref='MyImportCommand'/> cmdlet creates Foo objects from FooFormat files.
    /// </summary>
    /// <psoverride cref='MyBase.LiteralPath'>
    /// <summary>
    /// Specifies the FooFormat files to read. <psinclude span="common"/>
    /// </summary>
    /// </psoverride>
    [Cmdlet(...)]
    public class MyImportCommand : MyBase
    {
      // ...
    }


## XML Comments Best Practices

Note: 'compiler' refers to the C# or other .NET language compiler that generates the XmlDoc documentation file.

* Your project should compile without any warnings or errors relating to XML comments, especially those related to XML structure issues (missing closing tags etc) or `cref` code reference resolution.
* Malformed or unresolved `cref` attributes may produce incomplete or erroneous MAML documentation.
* Be aware that the compiler generally does not attempt to verify explicitly specified `cref` identifiers - that is, where a letter-colon prefix is used (eg, `T:System.String`). Invalid explicit identifiers may not generate a compiler warning, and will not be considered for refactoring (eg, update when a code element is renamed) - and as such are generally best avoided if possible.
* Explicit `cref` specification is often used to disambiguate between a type and a property named the same as a type - in this case, using the full namespace and type name (without a letter-colon prefix) can achieve the disambiguation.
* Explicitly specified `cref` identifiers must always be fully qualified. For example, use `P:System.String.Length`, not `P:String.Length`.