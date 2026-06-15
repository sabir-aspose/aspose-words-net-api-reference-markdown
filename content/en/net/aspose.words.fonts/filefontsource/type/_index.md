---
title: "Type"
second_title: "Aspose.Words for .NET"
description: "Discover the FileFontSource Type property to easily identify font source types, enhancing your design projects with precise typography solutions."
type: docs
url: "/net/aspose.words.fonts/filefontsource/type/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/filefontsource/type/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:37:29+00:00"
---
## FileFontSource.Type property {#filefontsourcetype-property}

Returns the type of the font source.

```csharp
public override FontSourceType Type { get; }
```

## Examples {#examples}

Shows how to use a font file in the local file system as a font source.

```csharp
FileFontSource fileFontSource = new FileFontSource(MyDir + "Alte DIN 1451 Mittelschrift.ttf", 0);

Document doc = new Document();
doc.FontSettings = new FontSettings();
doc.FontSettings.SetFontsSources(new FontSourceBase[] {fileFontSource});

Assert.That(fileFontSource.FilePath, Is.EqualTo(MyDir + "Alte DIN 1451 Mittelschrift.ttf"));
Assert.That(fileFontSource.Type, Is.EqualTo(FontSourceType.FontFile));
Assert.That(fileFontSource.Priority, Is.EqualTo(0));
```

### See Also {#see-also}

* enum [FontSourceType](../../fontsourcetype/)
* class [FileFontSource](../)
* namespace [Aspose.Words.Fonts](../../../aspose.words.fonts/)
* assembly [Aspose.Words](../../../)
