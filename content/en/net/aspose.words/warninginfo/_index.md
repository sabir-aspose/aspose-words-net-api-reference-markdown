---
title: "WarningInfo"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.WarningInfo class, which provides crucial insights into warnings during document loading or saving, enhancing your workflow efficiency."
type: docs
url: "/net/aspose.words/warninginfo/"
source_url: "https://reference.aspose.com/words/net/aspose.words/warninginfo/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:16:22+00:00"
---
## WarningInfo class {#warninginfo-class}

Contains information about a warning that Aspose.Words issued during document loading or saving.

To learn more, visit the [Programming with Documents](https://docs.aspose.com/words/net/programming-with-documents/) documentation article.

```csharp
public class WarningInfo
```

## Properties {#properties}

| Name | Description |
| --- | --- |
| [Description](../../aspose.words/warninginfo/description/) { get; } | Returns the description of the warning. |
| [Source](../../aspose.words/warninginfo/source/) { get; } | Returns the source of the warning. |
| [WarningType](../../aspose.words/warninginfo/warningtype/) { get; } | Returns the type of the warning. |

## Remarks {#remarks}

You do not create instances of this class. Objects of this class are created and passed by Aspose.Words to the [`Warning`](../iwarningcallback/warning/) method.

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

* namespace [Aspose.Words](../../aspose.words/)
* assembly [Aspose.Words](../../)
