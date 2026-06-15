---
title: "EmphasisMark"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words.EmphasisMark enum, featuring diverse emphasis types to enhance your document formatting. Elevate your text's impact today!"
type: docs
url: "/net/aspose.words/emphasismark/"
source_url: "https://reference.aspose.com/words/net/aspose.words/emphasismark/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:07:38+00:00"
---
## EmphasisMark enumeration {#emphasismark-enumeration}

Specifies possible types of emphasis mark.

```csharp
public enum EmphasisMark
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| None | `0` | No emphasis mark. |
| OverSolidCircle | `1` | Emphasis mark is a solid black circle displayed above text. |
| OverComma | `2` | Emphasis mark is a comma character displayed above text. |
| OverWhiteCircle | `3` | Emphasis mark is an empty white circle displayed above text. |
| UnderSolidCircle | `4` | Emphasis mark is a solid black circle displayed below text. |

## Examples {#examples}

Shows how to add additional character rendered above/below the glyph-character.

```csharp
DocumentBuilder builder = new DocumentBuilder();

// Possible types of emphasis mark:
// https://apireference.aspose.com/words/net/aspose.words/emphasismark
builder.Font.EmphasisMark = emphasisMark;

builder.Write("Emphasis text");
builder.Writeln();
builder.Font.ClearFormatting();
builder.Write("Simple text");

builder.Document.Save(ArtifactsDir + "Fonts.SetEmphasisMark.docx");
```

### See Also {#see-also}

* namespace [Aspose.Words](../../aspose.words/)
* assembly [Aspose.Words](../../)
