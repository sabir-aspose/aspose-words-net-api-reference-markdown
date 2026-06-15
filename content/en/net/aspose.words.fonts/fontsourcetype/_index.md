---
title: "FontSourceType"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words.Fonts.FontSourceType enum for efficient font source management. Optimize your document processing with flexible font options."
type: docs
url: "/net/aspose.words.fonts/fontsourcetype/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/fontsourcetype/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:38:17+00:00"
---
## FontSourceType enumeration {#fontsourcetype-enumeration}

Specifies the type of font source.

```csharp
public enum FontSourceType
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| FontFile | `0` | A [`FileFontSource`](../filefontsource/) object that represents single font file. |
| FontsFolder | `1` | A [`FolderFontSource`](../folderfontsource/) object that represents folder with font files. |
| MemoryFont | `2` | A [`MemoryFontSource`](../memoryfontsource/) object that represents single font in memory. |
| SystemFonts | `3` | A [`SystemFontSource`](../systemfontsource/) object that represents all fonts installed to the system. |
| FontStream | `4` | A [`StreamFontSource`](../streamfontsource/) object that represents a stream with font data. |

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

* namespace [Aspose.Words.Fonts](../../aspose.words.fonts/)
* assembly [Aspose.Words](../../)
