---
title: "JustificationMode"
second_title: "Aspose.Words for .NET"
description: "Discover how to optimize your document's character spacing with the JustificationMode property. Enhance readability and improve presentation effortlessly!"
type: docs
url: "/net/aspose.words/document/justificationmode/"
source_url: "https://reference.aspose.com/words/net/aspose.words/document/justificationmode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:04:37+00:00"
---
## Document.JustificationMode property {#documentjustificationmode-property}

Gets or sets the character spacing adjustment of a document.

```csharp
public JustificationMode JustificationMode { get; set; }
```

## Examples {#examples}

Shows how to manage character spacing control.

```csharp
Document doc = new Document(MyDir + "Document.docx");

JustificationMode justificationMode = doc.JustificationMode;
if (justificationMode == JustificationMode.Expand)
    doc.JustificationMode = JustificationMode.Compress;

doc.Save(ArtifactsDir + "Document.SetJustificationMode.docx");
```

### See Also {#see-also}

* enum [JustificationMode](../../../aspose.words.settings/justificationmode/)
* class [Document](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
