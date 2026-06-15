---
title: "FontFormat"
second_title: "Aspose.Words for .NET"
description: "Discover the HtmlFixedSaveOptions FontFormat property to customize font exporting. Easily set and optimize your default format to Woff for better performance."
type: docs
url: "/net/aspose.words.saving/htmlfixedsaveoptions/fontformat/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/htmlfixedsaveoptions/fontformat/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:50:36+00:00"
---
## HtmlFixedSaveOptions.FontFormat property {#htmlfixedsaveoptionsfontformat-property}

Gets or sets [`ExportFontFormat`](../../exportfontformat/) used for font exporting. Default value is Woff.

```csharp
public ExportFontFormat FontFormat { get; set; }
```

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

* enum [ExportFontFormat](../../exportfontformat/)
* class [HtmlFixedSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
