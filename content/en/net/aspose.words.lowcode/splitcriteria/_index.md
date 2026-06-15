---
title: "SplitCriteria"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words.LowCode.SplitCriteria enum for efficient document splitting. Optimize your workflow with versatile options for seamless part management."
type: docs
url: "/net/aspose.words.lowcode/splitcriteria/"
source_url: "https://reference.aspose.com/words/net/aspose.words.lowcode/splitcriteria/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:42:39+00:00"
---
## SplitCriteria enumeration {#splitcriteria-enumeration}

Specifies how the document is split into parts.

```csharp
public enum SplitCriteria
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Page | `0` | Specifies that the document is split into pages. |
| SectionBreak | `1` | Specifies that the document is split into parts at a section break of any type. |
| Style | `2` | Specifies that the document is split into parts at a paragraph formatted using the style specified in [`SplitStyle`](../splitoptions/splitstyle/). |

## Examples {#examples}

Shows how to split document by pages.

```csharp
string doc = MyDir + "Big document.docx";

SplitOptions options = new SplitOptions();
options.SplitCriteria = SplitCriteria.Page;
Splitter.Split(doc, ArtifactsDir + "LowCode.SplitDocument.1.docx", options);
Splitter.Split(doc, ArtifactsDir + "LowCode.SplitDocument.2.docx", SaveFormat.Docx, options);
```

### See Also {#see-also}

* namespace [Aspose.Words.LowCode](../../aspose.words.lowcode/)
* assembly [Aspose.Words](../../)
