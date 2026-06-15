---
title: "CodePage"
second_title: "Aspose.Words for .NET"
description: "Discover how to manage the VbaProject CodePage property to optimize your VBA project's code page settings for enhanced performance and compatibility."
type: docs
url: "/net/aspose.words.vba/vbaproject/codepage/"
source_url: "https://reference.aspose.com/words/net/aspose.words.vba/vbaproject/codepage/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:00:19+00:00"
---
## VbaProject.CodePage property {#vbaprojectcodepage-property}

Gets or sets the VBA project’s code page.

```csharp
public int CodePage { get; set; }
```

## Remarks {#remarks}

Please note that VBA is pre-Unicode feature and you have to explicitly set appropriate code page to preserve regional character sets.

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

* class [VbaProject](../)
* namespace [Aspose.Words.Vba](../../../aspose.words.vba/)
* assembly [Aspose.Words](../../../)
