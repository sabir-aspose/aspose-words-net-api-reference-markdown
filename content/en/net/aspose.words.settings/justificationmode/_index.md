---
title: "JustificationMode"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words JustificationMode enum for precise character spacing adjustments in your documents. Enhance readability with customizable settings!"
type: docs
url: "/net/aspose.words.settings/justificationmode/"
source_url: "https://reference.aspose.com/words/net/aspose.words.settings/justificationmode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:56:40+00:00"
---
## JustificationMode enumeration {#justificationmode-enumeration}

Specifies the character spacing adjustment for a document. The default value is `Expand`.

```csharp
public enum JustificationMode
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Expand | `0` | Do not compress character spacing. |
| Compress | `1` | Compress character spacing. |
| CompressKana | `2` | Compress, using rules of the kana syllabaries, Hiragana and Katakana. |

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

* namespace [Aspose.Words.Settings](../../aspose.words.settings/)
* assembly [Aspose.Words](../../)
