---
title: "RemoveCustomizations"
second_title: "Aspose.Words for .NET"
description: "Remove toolbar and keyboard customizations from Word documents to restore default settings and ensure a clean document experience."
type: docs
url: "/net/aspose.words/document/removecustomizations/"
source_url: "https://reference.aspose.com/words/net/aspose.words/document/removecustomizations/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:04:51+00:00"
---
## Document.RemoveCustomizations method {#documentremovecustomizations-method}

Removes toolbar and keyboard command customizations from the document.

```csharp
public void RemoveCustomizations()
```

## Examples {#examples}

Shows how to remove toolbar and keyboard command customizations from the document.

```csharp
Document doc = new Document(MyDir + "Customized menu.docx");

// Remove all custom document UI customizations, including custom context menu entries.
doc.RemoveCustomizations();

doc.Save(ArtifactsDir + "Document.RemoveCustomizations.docx");
```

### See Also {#see-also}

* class [Document](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
