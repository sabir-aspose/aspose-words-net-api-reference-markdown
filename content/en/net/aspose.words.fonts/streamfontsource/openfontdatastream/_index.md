---
title: "OpenFontDataStream"
second_title: "Aspose.Words for .NET"
description: "Discover the StreamFontSource OpenFontDataStream method to efficiently access font data streams on demand, enhancing your design workflow."
type: docs
url: "/net/aspose.words.fonts/streamfontsource/openfontdatastream/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/streamfontsource/openfontdatastream/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:38:34+00:00"
---
## StreamFontSource.OpenFontDataStream method {#streamfontsourceopenfontdatastream-method}

This method should open the stream with font data on demand.

```csharp
public abstract Stream OpenFontDataStream()
```

### Return Value {#return-value}

Font data stream.

## Remarks {#remarks}

The stream will be closed after reading. There is no need to close it explicitly.

## Examples {#examples}

Shows how to load fonts from stream.

```csharp
FontSettings fontSettings = new FontSettings();
fontSettings.SetFontsSources(new FontSourceBase[] {new StreamFontSourceFile()});

DocumentBuilder builder = new DocumentBuilder();
builder.Document.FontSettings = fontSettings;
builder.Font.Name = "Kreon-Regular";
builder.Writeln("Test aspose text when saving to PDF.");

builder.Document.Save(ArtifactsDir + "FontSettings.StreamFontSourceFileRendering.pdf");
```

Shows how to load fonts from stream (StreamFontSourceFile).

```csharp
/// <summary>
/// Load the font data only when required instead of storing it in the memory
/// for the entire lifetime of the "FontSettings" object.
/// </summary>
private class StreamFontSourceFile : StreamFontSource
{
    public override Stream OpenFontDataStream()
    {
        return File.OpenRead(FontsDir + "Kreon-Regular.ttf");
    }
}
```

### See Also {#see-also}

* class [StreamFontSource](../)
* namespace [Aspose.Words.Fonts](../../../aspose.words.fonts/)
* assembly [Aspose.Words](../../../)
