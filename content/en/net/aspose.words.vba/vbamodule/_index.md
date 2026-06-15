---
title: "VbaModule"
second_title: "Aspose.Words for .NET"
description: "Unlock the power of Aspose.Words.Vba.VbaModule for seamless access to your VBA project modules. Enhance productivity and streamline your document automation!"
type: docs
url: "/net/aspose.words.vba/vbamodule/"
source_url: "https://reference.aspose.com/words/net/aspose.words.vba/vbamodule/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:00:07+00:00"
---
## VbaModule class {#vbamodule-class}

Provides access to VBA project module.

To learn more, visit the [Working with VBA Macros](https://docs.aspose.com/words/net/working-with-vba-macros/) documentation article.

```csharp
public class VbaModule
```

## Constructors {#constructors}

| Name | Description |
| --- | --- |
| [VbaModule](vbamodule/)() | Creates an empty module. |

## Properties {#properties}

| Name | Description |
| --- | --- |
| [Name](../../aspose.words.vba/vbamodule/name/) { get; set; } | Gets or sets VBA project module name. |
| [SourceCode](../../aspose.words.vba/vbamodule/sourcecode/) { get; set; } | Gets or sets VBA project module source code. |
| [Type](../../aspose.words.vba/vbamodule/type/) { get; set; } | Specifies whether the module is a procedural module, document module, class module, or designer module. |

## Methods {#methods}

| Name | Description |
| --- | --- |
| [Clone](../../aspose.words.vba/vbamodule/clone/)() | Performs a copy of the `VbaModule`. |

## Examples {#examples}

Shows how to access a document’s VBA project information.

```csharp
Document doc = new Document(MyDir + "VBA project.docm");

// A VBA project contains a collection of VBA modules.
VbaProject vbaProject = doc.VbaProject;
Console.WriteLine(vbaProject.IsSigned
    ? $"Project name: {vbaProject.Name} signed; Project code page: {vbaProject.CodePage}; Modules count: {vbaProject.Modules.Count()}\n"
    : $"Project name: {vbaProject.Name} not signed; Project code page: {vbaProject.CodePage}; Modules count: {vbaProject.Modules.Count()}\n");

VbaModuleCollection vbaModules = doc.VbaProject.Modules;

Assert.That(3, Is.EqualTo(vbaModules.Count()));

foreach (VbaModule module in vbaModules)
    Console.WriteLine($"Module name: {module.Name};\nModule code:\n{module.SourceCode}\n");

// Set new source code for VBA module. You can access VBA modules in the collection either by index or by name.
vbaModules[0].SourceCode = "Your VBA code...";
vbaModules["Module1"].SourceCode = "Your VBA code...";

// Remove a module from the collection.
vbaModules.Remove(vbaModules[2]);
```

### See Also {#see-also}

* namespace [Aspose.Words.Vba](../../aspose.words.vba/)
* assembly [Aspose.Words](../../)
