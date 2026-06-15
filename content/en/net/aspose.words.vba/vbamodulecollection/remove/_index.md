---
title: "Remove"
second_title: "Aspose.Words for .NET"
description: "Effortlessly remove specific modules from your VbaModuleCollection with our easy-to-use Remove method. Streamline your VBA projects today!"
type: docs
url: "/net/aspose.words.vba/vbamodulecollection/remove/"
source_url: "https://reference.aspose.com/words/net/aspose.words.vba/vbamodulecollection/remove/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:00:16+00:00"
---
## VbaModuleCollection.Remove method {#vbamodulecollectionremove-method}

Removes the specified module from the collection.

```csharp
public void Remove(VbaModule module)
```

| Parameter | Type | Description |
| --- | --- | --- |
| module | VbaModule | The module to remove. |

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

* class [VbaModule](../../vbamodule/)
* class [VbaModuleCollection](../)
* namespace [Aspose.Words.Vba](../../../aspose.words.vba/)
* assembly [Aspose.Words](../../../)
