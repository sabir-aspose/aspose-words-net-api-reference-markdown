---
title: "VbaModule"
second_title: "Aspose.Words for .NET"
description: "Effortlessly create empty VBA modules with our VbaModule constructor. Streamline your coding process and enhance your development workflow today!"
type: docs
url: "/net/aspose.words.vba/vbamodule/vbamodule/"
source_url: "https://reference.aspose.com/words/net/aspose.words.vba/vbamodule/vbamodule/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:00:11+00:00"
---
## VbaModule constructor {#vbamodule-constructor}

Creates an empty module.

```csharp
public VbaModule()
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

* class [VbaModule](../)
* namespace [Aspose.Words.Vba](../../../aspose.words.vba/)
* assembly [Aspose.Words](../../../)
