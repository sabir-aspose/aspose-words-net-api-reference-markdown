---
title: "PageHorizontalAlignment"
second_title: "Aspose.Words for .NET"
description: "Discover the HtmlFixedSaveOptions PageHorizontalAlignment property to easily control page alignment in HTML documents. Default set to Center for optimal presentation."
type: docs
url: "/net/aspose.words.saving/htmlfixedsaveoptions/pagehorizontalalignment/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/htmlfixedsaveoptions/pagehorizontalalignment/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:50:39+00:00"
---
## HtmlFixedSaveOptions.PageHorizontalAlignment property {#htmlfixedsaveoptionspagehorizontalalignment-property}

Specifies the horizontal alignment of pages in an HTML document. Default value is Center.

```csharp
public HtmlFixedPageHorizontalAlignment PageHorizontalAlignment { get; set; }
```

## Examples {#examples}

Shows how to set the horizontal alignment of pages when saving a document to HTML.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");

HtmlFixedSaveOptions htmlFixedSaveOptions = new HtmlFixedSaveOptions
{
    PageHorizontalAlignment = pageHorizontalAlignment
};

doc.Save(ArtifactsDir + "HtmlFixedSaveOptions.HorizontalAlignment.html", htmlFixedSaveOptions);

string outDocContents = File.ReadAllText(ArtifactsDir + "HtmlFixedSaveOptions.HorizontalAlignment/styles.css");

switch (pageHorizontalAlignment)
{
    case HtmlFixedPageHorizontalAlignment.Center:
        Assert.That(Regex.Match(outDocContents,
            "[.]awpage { position:relative; border:solid 1pt black; margin:10pt auto 10pt auto; overflow:hidden; }").Success, Is.True);
        break;
    case HtmlFixedPageHorizontalAlignment.Left:
        Assert.That(Regex.Match(outDocContents,
            "[.]awpage { position:relative; border:solid 1pt black; margin:10pt auto 10pt 10pt; overflow:hidden; }").Success, Is.True);
        break;
    case HtmlFixedPageHorizontalAlignment.Right:
        Assert.That(Regex.Match(outDocContents,
            "[.]awpage { position:relative; border:solid 1pt black; margin:10pt 10pt 10pt auto; overflow:hidden; }").Success, Is.True);
        break;
}
```

### See Also {#see-also}

* enum [HtmlFixedPageHorizontalAlignment](../../htmlfixedpagehorizontalalignment/)
* class [HtmlFixedSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
