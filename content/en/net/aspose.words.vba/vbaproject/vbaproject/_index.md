---
title: "VbaProject"
second_title: "Aspose.Words for .NET"
description: "Create a new VbaProject effortlessly with our constructor tool. Start your programming journey with a blank project and unleash your creativity!"
type: docs
url: "/net/aspose.words.vba/vbaproject/vbaproject/"
source_url: "https://reference.aspose.com/words/net/aspose.words.vba/vbaproject/vbaproject/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:00:23+00:00"
---
## VbaProject constructor {#vbaproject-constructor}

Creates a blank [`VbaProject`](../).

```csharp
public VbaProject()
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

* class [VbaProject](../)
* namespace [Aspose.Words.Vba](../../../aspose.words.vba/)
* assembly [Aspose.Words](../../../)
