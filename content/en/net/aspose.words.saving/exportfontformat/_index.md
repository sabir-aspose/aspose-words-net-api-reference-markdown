---
title: "ExportFontFormat"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words.Saving.ExportFontFormat enum for optimal font export when rendering to HTML fixed format. Enhance your document's visual quality!"
type: docs
url: "/net/aspose.words.saving/exportfontformat/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/exportfontformat/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:50:03+00:00"
---
## ExportFontFormat enumeration {#exportfontformat-enumeration}

Indicates the format that is used to export fonts while rendering to HTML fixed format.

```csharp
public enum ExportFontFormat
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Woff | `0` | WOFF (Web Open Font Format). |
| Ttf | `1` | TTF (TrueType Font format). |

## Examples {#examples}

Shows how use fonts only from the target machine when saving a document to HTML.

```csharp
Document doc = new Document(MyDir + "Bullet points with alternative font.docx");

HtmlFixedSaveOptions saveOptions = new HtmlFixedSaveOptions
{
    ExportEmbeddedCss = true,
    UseTargetMachineFonts = useTargetMachineFonts,
    FontFormat = ExportFontFormat.Ttf,
    ExportEmbeddedFonts = false,
};

doc.Save(ArtifactsDir + "HtmlFixedSaveOptions.UsingMachineFonts.html", saveOptions);

string outDocContents = File.ReadAllText(ArtifactsDir + "HtmlFixedSaveOptions.UsingMachineFonts.html");

if (useTargetMachineFonts)
    Assert.That(Regex.Match(outDocContents, "@font-face").Success, Is.False);
else
    Assert.That(Regex.Match(outDocContents,
        "@font-face { font-family:'Arial'; font-style:normal; font-weight:normal; src:local[(]'☺'[)], " +
        "url[(]'HtmlFixedSaveOptions.UsingMachineFonts/font001.ttf'[)] format[(]'truetype'[)]; }").Success, Is.True);
```

### See Also {#see-also}

* property [FontFormat](../htmlfixedsaveoptions/fontformat/)
* namespace [Aspose.Words.Saving](../../aspose.words.saving/)
* assembly [Aspose.Words](../../)
