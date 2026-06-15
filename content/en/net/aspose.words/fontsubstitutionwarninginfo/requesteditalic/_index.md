---
title: "RequestedItalic"
second_title: "Aspose.Words for .NET"
description: "FontSubstitutionWarningInfo.RequestedItalic property shows whether italic font style was requested in Aspose.Words."
type: docs
url: "/net/aspose.words/fontsubstitutionwarninginfo/requesteditalic/"
source_url: "https://reference.aspose.com/words/net/aspose.words/fontsubstitutionwarninginfo/requesteditalic/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:08:45+00:00"
---
## FontSubstitutionWarningInfo.RequestedItalic property {#fontsubstitutionwarninginforequesteditalic-property}

Indicates whether italic style was requested.

```csharp
public bool RequestedItalic { get; }
```

## Examples {#examples}

Shows how to get additional information about font substitution.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");

WarningInfoCollection callback = new WarningInfoCollection();
doc.WarningCallback = callback;

FontSettings fontSettings = new FontSettings();
fontSettings.SubstitutionSettings.DefaultFontSubstitution.DefaultFontName = "Arial";
fontSettings.SetFontsFolder(FontsDir, false);
fontSettings.SubstitutionSettings.TableSubstitution.AddSubstitutes("Arial", "Arvo", "Slab");

doc.FontSettings = fontSettings;
doc.Save(ArtifactsDir + "FontSettings.SubstitutionWarnings.pdf");

FontSubstitutionWarningInfo warningInfo = (FontSubstitutionWarningInfo)callback[0];
Assert.That(warningInfo.Source, Is.EqualTo(WarningSource.Layout));
Assert.That(warningInfo.WarningType, Is.EqualTo(WarningType.FontSubstitution));
Assert.That(warningInfo.Reason, Is.EqualTo(FontSubstitutionReason.TableSubstitutionRule));
Assert.That(warningInfo.Description, Is.EqualTo("Font \'Arial\' has not been found. Using \'Arvo\' font instead. Reason: table substitution."));
Assert.That(warningInfo.RequestedBold, Is.True);
Assert.That(warningInfo.RequestedItalic, Is.False);
Assert.That(warningInfo.RequestedFamilyName, Is.EqualTo("Arial"));
```

### See Also {#see-also}

* class [FontSubstitutionWarningInfo](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
