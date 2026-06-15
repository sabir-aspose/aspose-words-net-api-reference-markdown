---
title: "IsProtected"
second_title: "Aspose.Words for .NET"
description: "Discover if your VbaProject is password protected with the IsProtected property. Ensure your code's security and streamline project management effectively!"
type: docs
url: "/net/aspose.words.vba/vbaproject/isprotected/"
source_url: "https://reference.aspose.com/words/net/aspose.words.vba/vbaproject/isprotected/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:00:20+00:00"
---
## VbaProject.IsProtected property {#vbaprojectisprotected-property}

Shows whether the [`VbaProject`](../) is password protected.

```csharp
public bool IsProtected { get; }
```

## Examples {#examples}

Shows whether the VbaProject is password protected.

```csharp
Document doc = new Document(MyDir + "Vba protected.docm");
Assert.That(doc.VbaProject.IsProtected, Is.True);
```

### See Also {#see-also}

* class [VbaProject](../)
* namespace [Aspose.Words.Vba](../../../aspose.words.vba/)
* assembly [Aspose.Words](../../../)
