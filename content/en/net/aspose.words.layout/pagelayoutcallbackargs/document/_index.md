---
title: "Document"
second_title: "Aspose.Words for .NET"
description: "Discover the PageLayoutCallbackArgs Document property to efficiently access and manage your document data. Enhance your workflow today!"
type: docs
url: "/net/aspose.words.layout/pagelayoutcallbackargs/document/"
source_url: "https://reference.aspose.com/words/net/aspose.words.layout/pagelayoutcallbackargs/document/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:39:26+00:00"
---
## PageLayoutCallbackArgs.Document property {#pagelayoutcallbackargsdocument-property}

Gets document.

```csharp
public Document Document { get; }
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

* class [Document](../../../aspose.words/document/)
* class [PageLayoutCallbackArgs](../)
* namespace [Aspose.Words.Layout](../../../aspose.words.layout/)
* assembly [Aspose.Words](../../../)
