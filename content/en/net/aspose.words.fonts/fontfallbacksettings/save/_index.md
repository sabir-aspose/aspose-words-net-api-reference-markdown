---
title: "Save"
second_title: "Aspose.Words for .NET"
description: "Effortlessly save your FontFallbackSettings with our intuitive Save method. Preserve your custom fallback settings for seamless font management."
type: docs
url: "/net/aspose.words.fonts/fontfallbacksettings/save/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/fontfallbacksettings/save/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:37:44+00:00"
---
## Save(*Stream*) {#save}

Saves the current fallback settings to stream.

```csharp
public void Save(Stream outputStream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| outputStream | Stream | Output stream. |

## Examples {#examples}

Shows how to load and save font fallback settings to/from a stream.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");

// Load an XML document that defines a set of font fallback settings.
using (FileStream fontFallbackStream = new FileStream(MyDir + "Font fallback rules.xml", FileMode.Open))
{
    FontSettings fontSettings = new FontSettings();
    fontSettings.FallbackSettings.Load(fontFallbackStream);

    doc.FontSettings = fontSettings;
}

doc.Save(ArtifactsDir + "FontSettings.LoadFontFallbackSettingsFromStream.pdf");

// Use a stream to save our document's current font fallback settings as an XML document.
using (FileStream fontFallbackStream =
    new FileStream(ArtifactsDir + "FallbackSettings.xml", FileMode.Create))
{
    doc.FontSettings.FallbackSettings.Save(fontFallbackStream);
}
```

### See Also {#see-also}

* class [FontFallbackSettings](../)
* namespace [Aspose.Words.Fonts](../../../aspose.words.fonts/)
* assembly [Aspose.Words](../../../)

---

## Save(*string*) {#save_1}

Saves the current fallback settings to file.

```csharp
public void Save(string fileName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | String | Output file name. |

## Examples {#examples-1}

Shows how to load and save font fallback settings to/from an XML document in the local file system.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");

// Load an XML document that defines a set of font fallback settings.
FontSettings fontSettings = new FontSettings();
fontSettings.FallbackSettings.Load(MyDir + "Font fallback rules.xml");

doc.FontSettings = fontSettings;
doc.Save(ArtifactsDir + "FontSettings.LoadFontFallbackSettingsFromFile.pdf");

// Save our document's current font fallback settings as an XML document.
doc.FontSettings.FallbackSettings.Save(ArtifactsDir + "FallbackSettings.xml");
```

### See Also {#see-also-1}

* class [FontFallbackSettings](../)
* namespace [Aspose.Words.Fonts](../../../aspose.words.fonts/)
* assembly [Aspose.Words](../../../)
