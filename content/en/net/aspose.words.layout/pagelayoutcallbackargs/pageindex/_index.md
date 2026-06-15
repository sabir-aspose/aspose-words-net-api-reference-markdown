---
title: "PageIndex"
second_title: "Aspose.Words for .NET"
description: "Discover the PageIndex property of PageLayoutCallbackArgs, which provides the 0-based index of the related document page. Get accurate page tracking and reflow insights!"
type: docs
url: "/net/aspose.words.layout/pagelayoutcallbackargs/pageindex/"
source_url: "https://reference.aspose.com/words/net/aspose.words.layout/pagelayoutcallbackargs/pageindex/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:39:27+00:00"
---
## PageLayoutCallbackArgs.PageIndex property {#pagelayoutcallbackargspageindex-property}

Gets 0-based index of the page in the document this event relates to. Returns negative value if there is no associated page, or if page was removed during reflow.

```csharp
public int PageIndex { get; }
```

## Examples {#examples}

Shows how to track layout changes with a layout callback.

```csharp
Document doc = new Document();
doc.BuiltInDocumentProperties.Title = "My Document";

DocumentBuilder builder = new DocumentBuilder(doc);
builder.Writeln("Hello world!");

doc.LayoutOptions.Callback = new RenderPageLayoutCallback();
doc.UpdatePageLayout();

doc.Save(ArtifactsDir + "Layout.PageLayoutCallback.pdf");
```

Shows how to track layout changes with a layout callback (RenderPageLayoutCallback).

```csharp
/// <summary>
/// Notifies us when we save the document to a fixed page format
/// and renders a page that we perform a page reflow on to an image in the local file system.
/// </summary>
private class RenderPageLayoutCallback : IPageLayoutCallback
{
    public void Notify(PageLayoutCallbackArgs a)
    {
        switch (a.Event)
        {
            case PageLayoutEvent.PartReflowFinished:
                NotifyPartFinished(a);
                break;
            case PageLayoutEvent.ConversionFinished:
                NotifyConversionFinished(a);
                break;
        }
    }

    private void NotifyPartFinished(PageLayoutCallbackArgs a)
    {
        Console.WriteLine($"Part at page {a.PageIndex + 1} reflow.");
        RenderPage(a, a.PageIndex);
    }

    private void NotifyConversionFinished(PageLayoutCallbackArgs a)
    {
        Console.WriteLine($"Document \"{a.Document.BuiltInDocumentProperties.Title}\" converted to page format.");
    }

    private void RenderPage(PageLayoutCallbackArgs a, int pageIndex)
    {
        ImageSaveOptions saveOptions = new ImageSaveOptions(SaveFormat.Png) { PageSet = new PageSet(pageIndex) };

        using (FileStream stream =
            new FileStream(ArtifactsDir + $@"PageLayoutCallback.page-{pageIndex + 1} {++mNum}.png",
                FileMode.Create))
            a.Document.Save(stream, saveOptions);
    }

    private int mNum;
}
```

### See Also {#see-also}

* class [PageLayoutCallbackArgs](../)
* namespace [Aspose.Words.Layout](../../../aspose.words.layout/)
* assembly [Aspose.Words](../../../)
