---
title: "FontData"
second_title: "Aspose.Words for .NET"
description: "Discover MemoryFontSource's FontData property for seamless binary font integration. Enhance your projects with efficient font management solutions."
type: docs
url: "/net/aspose.words.fonts/memoryfontsource/fontdata/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/memoryfontsource/fontdata/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:38:25+00:00"
---
## MemoryFontSource.FontData property {#memoryfontsourcefontdata-property}

Binary font data.

```csharp
public byte[] FontData { get; }
```

## Examples {#examples}

Shows how to use a byte array with data from a font file as a font source.

```csharp
byte[] fontBytes = File.ReadAllBytes(MyDir + "Alte DIN 1451 Mittelschrift.ttf");
MemoryFontSource memoryFontSource = new MemoryFontSource(fontBytes, 0);

Document doc = new Document();
doc.FontSettings = new FontSettings();
doc.FontSettings.SetFontsSources(new FontSourceBase[] {memoryFontSource});

Assert.That(memoryFontSource.Type, Is.EqualTo(FontSourceType.MemoryFont));
Assert.That(memoryFontSource.Priority, Is.EqualTo(0));
```

### See Also {#see-also}

* class [MemoryFontSource](../)
* namespace [Aspose.Words.Fonts](../../../aspose.words.fonts/)
* assembly [Aspose.Words](../../../)
