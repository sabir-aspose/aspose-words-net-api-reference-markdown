---
title: "LoadMsOfficeFallbackSettings"
second_title: "Aspose.Words for .NET"
description: "Discover the FontFallbackSettings LoadMsOfficeFallbackSettings method to easily implement Microsoft Word-like fallback settings with Office fonts for seamless integration."
type: docs
url: "/net/aspose.words.fonts/fontfallbacksettings/loadmsofficefallbacksettings/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/fontfallbacksettings/loadmsofficefallbacksettings/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:37:42+00:00"
---
## FontFallbackSettings.LoadMsOfficeFallbackSettings method {#fontfallbacksettingsloadmsofficefallbacksettings-method}

Loads predefined fallback settings which mimics the Microsoft Word fallback and uses Microsoft office fonts.

```csharp
public void LoadMsOfficeFallbackSettings()
```

## Examples {#examples}

Shows how to load pre-defined fallback font settings.

```csharp
Document doc = new Document();

FontSettings fontSettings = new FontSettings();
doc.FontSettings = fontSettings;
FontFallbackSettings fontFallbackSettings = fontSettings.FallbackSettings;

// Save the default fallback font scheme to an XML document.
// For example, one of the elements has a value of "0C00-0C7F" for Range and a corresponding "Vani" value for FallbackFonts.
// This means that if the font some text is using does not have symbols for the 0x0C00-0x0C7F Unicode block,
// the fallback scheme will use symbols from the "Vani" font substitute.
fontFallbackSettings.Save(ArtifactsDir + "FontSettings.FallbackSettings.Default.xml");

// Below are two pre-defined font fallback schemes we can choose from.
// 1 -  Use the default Microsoft Office scheme, which is the same one as the default:
fontFallbackSettings.LoadMsOfficeFallbackSettings();
fontFallbackSettings.Save(ArtifactsDir + "FontSettings.FallbackSettings.LoadMsOfficeFallbackSettings.xml");

// 2 -  Use the scheme built from Google Noto fonts:
fontFallbackSettings.LoadNotoFallbackSettings();
fontFallbackSettings.Save(ArtifactsDir + "FontSettings.FallbackSettings.LoadNotoFallbackSettings.xml");
```

### See Also {#see-also}

* class [FontFallbackSettings](../)
* namespace [Aspose.Words.Fonts](../../../aspose.words.fonts/)
* assembly [Aspose.Words](../../../)
