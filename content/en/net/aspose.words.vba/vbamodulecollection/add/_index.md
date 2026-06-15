---
title: "Add"
second_title: "Aspose.Words for .NET"
description: "Effortlessly enhance your VBA projects with the VbaModuleCollection Add method, allowing seamless addition of modules for improved functionality."
type: docs
url: "/net/aspose.words.vba/vbamodulecollection/add/"
source_url: "https://reference.aspose.com/words/net/aspose.words.vba/vbamodulecollection/add/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:00:13+00:00"
---
## VbaModuleCollection.Add method {#vbamodulecollectionadd-method}

Adds a module to the collection.

```csharp
public void Add(VbaModule vbaModule)
```

## Examples {#examples}

Shows how to create a VBA project using macros.

```csharp
Document doc = new Document();

// Create a new VBA project.
VbaProject project = new VbaProject();
project.Name = "Aspose.Project";
doc.VbaProject = project;

// Create a new module and specify a macro source code.
VbaModule module = new VbaModule();
module.Name = "Aspose.Module";
module.Type = VbaModuleType.ProceduralModule;
module.SourceCode = "New source code";

// Add the module to the VBA project.
doc.VbaProject.Modules.Add(module);

doc.Save(ArtifactsDir + "VbaProject.CreateVBAMacros.docm");
```

### See Also {#see-also}

* class [VbaModule](../../vbamodule/)
* class [VbaModuleCollection](../)
* namespace [Aspose.Words.Vba](../../../aspose.words.vba/)
* assembly [Aspose.Words](../../../)
