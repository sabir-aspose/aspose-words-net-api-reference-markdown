---
title: "KeepOriginalFontMetrics"
second_title: "Aspose.Words for .NET"
description: "Discover the LayoutOptions KeepOriginalFontMetrics property, control font metrics during substitution for consistent design. Default setting is true."
type: docs
url: "/net/aspose.words.layout/layoutoptions/keeporiginalfontmetrics/"
source_url: "https://reference.aspose.com/words/net/aspose.words.layout/layoutoptions/keeporiginalfontmetrics/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:39:20+00:00"
---
## LayoutOptions.KeepOriginalFontMetrics property {#layoutoptionskeeporiginalfontmetrics-property}

Gets or sets an indication of whether the original font metrics should be used after font substitution. Default is `true`.

```csharp
public bool KeepOriginalFontMetrics { get; set; }
```

## Examples {#examples}

Shows how to set the property for finding the closest match for a missing font from the available font sources.

```csharp
// Open a document that contains text formatted with a font that does not exist in any of our font sources.
Document doc = new Document(MyDir + "Missing font.docx");

// Assign a callback for handling font substitution warnings.
WarningInfoCollection warningCollector = new WarningInfoCollection();
doc.WarningCallback = warningCollector;

// Set a default font name and enable font substitution.
FontSettings fontSettings = new FontSettings();
fontSettings.SubstitutionSettings.DefaultFontSubstitution.DefaultFontName = "Arial";
fontSettings.SubstitutionSettings.FontInfoSubstitution.Enabled = true;

// Original font metrics should be used after font substitution.
doc.LayoutOptions.KeepOriginalFontMetrics = true;

// We will get a font substitution warning if we save a document with a missing font.
doc.FontSettings = fontSettings;
doc.Save(ArtifactsDir + "FontSettings.EnableFontSubstitution.pdf");

foreach (WarningInfo info in warningCollector)
{
    if (info.WarningType == WarningType.FontSubstitution)
        Console.WriteLine(info.Description);
}
```

### See Also {#see-also}

* class [LayoutOptions](../)
* namespace [Aspose.Words.Layout](../../../aspose.words.layout/)
* assembly [Aspose.Words](../../../)
