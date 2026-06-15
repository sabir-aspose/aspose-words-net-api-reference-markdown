---
title: "EmbeddedFontFormat"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.EmbeddedFontFormat enum, which defines the formats of embedded fonts in the FontInfo object for enhanced document styling."
type: docs
url: "/net/aspose.words.fonts/embeddedfontformat/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/embeddedfontformat/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:37:24+00:00"
---
## EmbeddedFontFormat enumeration {#embeddedfontformat-enumeration}

Specifies format of particular embedded font inside [`FontInfo`](../fontinfo/) object.

When saving a document to a file, only embedded fonts of corresponding format are written down.

```csharp
public enum EmbeddedFontFormat
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| EmbeddedOpenType | `0` | Specifies Embedded OpenType (EOT) File Format. |
| OpenType | `1` | Specifies font, embedded as plain copy of OpenType (TrueType) font file. |

## Examples {#examples}

Shows how to extract an embedded font from a document, and save it to the local file system.

```csharp
Document doc = new Document(MyDir + "Embedded font.docx");

FontInfo embeddedFont = doc.FontInfos["Alte DIN 1451 Mittelschrift"];
byte[] embeddedFontBytes = embeddedFont.GetEmbeddedFont(EmbeddedFontFormat.OpenType, EmbeddedFontStyle.Regular);
File.WriteAllBytes(ArtifactsDir + "Alte DIN 1451 Mittelschrift.ttf", embeddedFontBytes);

// Embedded font formats may be different in other formats such as .doc.
// We need to know the correct format before we can extract the font.
doc = new Document(MyDir + "Embedded font.doc");

Assert.That(doc.FontInfos["Alte DIN 1451 Mittelschrift"].GetEmbeddedFont(EmbeddedFontFormat.OpenType, EmbeddedFontStyle.Regular), Is.Null);
Assert.That(doc.FontInfos["Alte DIN 1451 Mittelschrift"].GetEmbeddedFont(EmbeddedFontFormat.EmbeddedOpenType, EmbeddedFontStyle.Regular), Is.Not.Null);

// Also, we can convert embedded OpenType format, which comes from .doc documents, to OpenType.
embeddedFontBytes = doc.FontInfos["Alte DIN 1451 Mittelschrift"].GetEmbeddedFontAsOpenType(EmbeddedFontStyle.Regular);

File.WriteAllBytes(ArtifactsDir + "Alte DIN 1451 Mittelschrift.otf", embeddedFontBytes);
```

### See Also {#see-also}

* namespace [Aspose.Words.Fonts](../../aspose.words.fonts/)
* assembly [Aspose.Words](../../)
