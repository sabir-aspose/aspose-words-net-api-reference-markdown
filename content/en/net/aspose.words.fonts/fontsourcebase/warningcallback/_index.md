---
title: "WarningCallback"
second_title: "Aspose.Words for .NET"
description: "Discover the FontSourceBase WarningCallback property, essential for ensuring formatting fidelity by detecting issues during font source processing."
type: docs
url: "/net/aspose.words.fonts/fontsourcebase/warningcallback/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/fontsourcebase/warningcallback/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:38:16+00:00"
---
## FontSourceBase.WarningCallback property {#fontsourcebasewarningcallback-property}

Called during processing of font source when an issue is detected that might result in formatting fidelity loss.

```csharp
public IWarningCallback WarningCallback { get; set; }
```

## Examples {#examples}

Shows how to call warning callback when the font sources working with.

```csharp
FontSettings settings = new FontSettings();
settings.SetFontsFolder("bad folder?", false);

FontSourceBase source = settings.GetFontsSources()[0];
FontSourceWarningCollector callback = new FontSourceWarningCollector();
source.WarningCallback = callback;

// Get the list of fonts to call warning callback.
IList<PhysicalFontInfo> fontInfos = source.GetAvailableFonts();

Assert.That(callback.FontSubstitutionWarnings[0].Description
    .Contains("Error loading font from the folder \"bad folder?\""), Is.True);
```

Shows how to call warning callback when the font sources working with (FontSourceWarningCollector).

```csharp
private class FontSourceWarningCollector : IWarningCallback
{
    /// <summary>
    /// Called every time a warning occurs during processing of font source.
    /// </summary>
    public void Warning(WarningInfo info)
    {
        FontSubstitutionWarnings.Warning(info);
    }

    public readonly WarningInfoCollection FontSubstitutionWarnings = new WarningInfoCollection();
}
```

### See Also {#see-also}

* interface [IWarningCallback](../../../aspose.words/iwarningcallback/)
* class [FontSourceBase](../)
* namespace [Aspose.Words.Fonts](../../../aspose.words.fonts/)
* assembly [Aspose.Words](../../../)
