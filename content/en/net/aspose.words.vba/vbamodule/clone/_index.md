---
title: "Clone"
second_title: "Aspose.Words for .NET"
description: "Effortlessly duplicate your VbaModule with the Clone method. Streamline your coding process and enhance productivity with this powerful feature."
type: docs
url: "/net/aspose.words.vba/vbamodule/clone/"
source_url: "https://reference.aspose.com/words/net/aspose.words.vba/vbamodule/clone/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:00:08+00:00"
---
## VbaModule.Clone method {#vbamoduleclone-method}

Performs a copy of the [`VbaModule`](../).

```csharp
public VbaModule Clone()
```

### Return Value {#return-value}

The cloned [`VbaModule`](../).

## Examples {#examples}

Shows how to deep clone a VBA project and module.

```csharp
Document doc = new Document(MyDir + "VBA project.docm");
Document destDoc = new Document();

VbaProject copyVbaProject = doc.VbaProject.Clone();
destDoc.VbaProject = copyVbaProject;

// In the destination document, we already have a module named "Module1"
// because we cloned it along with the project. We will need to remove the module.
VbaModule oldVbaModule = destDoc.VbaProject.Modules["Module1"];
VbaModule copyVbaModule = doc.VbaProject.Modules["Module1"].Clone();
destDoc.VbaProject.Modules.Remove(oldVbaModule);
destDoc.VbaProject.Modules.Add(copyVbaModule);

destDoc.Save(ArtifactsDir + "VbaProject.CloneVbaProject.docm");
```

### See Also {#see-also}

* class [VbaModule](../)
* namespace [Aspose.Words.Vba](../../../aspose.words.vba/)
* assembly [Aspose.Words](../../../)
