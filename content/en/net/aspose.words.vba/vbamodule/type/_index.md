---
title: "Type"
second_title: "Aspose.Words for .NET"
description: "Discover the VbaModule Type property, define your modules as procedural, document, class, or designer for enhanced functionality and organization."
type: docs
url: "/net/aspose.words.vba/vbamodule/type/"
source_url: "https://reference.aspose.com/words/net/aspose.words.vba/vbamodule/type/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:00:10+00:00"
---
## VbaModule.Type property {#vbamoduletype-property}

Specifies whether the module is a procedural module, document module, class module, or designer module.

```csharp
public VbaModuleType Type { get; set; }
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

* enum [VbaModuleType](../../vbamoduletype/)
* class [VbaModule](../)
* namespace [Aspose.Words.Vba](../../../aspose.words.vba/)
* assembly [Aspose.Words](../../../)
