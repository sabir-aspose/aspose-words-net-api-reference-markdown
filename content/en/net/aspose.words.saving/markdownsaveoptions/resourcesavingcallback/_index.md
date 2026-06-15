---
title: "ResourceSavingCallback"
second_title: "Aspose.Words for .NET"
description: "Control how images and resources are saved when exporting Word to Markdown with ResourceSavingCallback for flexible document output."
type: docs
url: "/net/aspose.words.saving/markdownsaveoptions/resourcesavingcallback/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/markdownsaveoptions/resourcesavingcallback/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:52:22+00:00"
---
## MarkdownSaveOptions.ResourceSavingCallback property {#markdownsaveoptionsresourcesavingcallback-property}

Allows to control how resources are saved when a document is exported to Markdown format.

```csharp
public IResourceSavingCallback ResourceSavingCallback { get; set; }
```

## Remarks {#remarks}

Note, there is only one type of resources in Markdown. These are images. When you specify both [`ImageSavingCallback`](../imagesavingcallback/) and `ResourceSavingCallback`, then first is called `ResourceSavingCallback`. However, note it is not necessary to have both implementations, as [`ImageSavingArgs`](../../imagesavingargs/) is actually a subset of [`ResourceSavingArgs`](../../resourcesavingargs/).

## Examples {#examples}

Shows how to use a callback to change the resource URI.

```csharp
public void ResourceSavingCallback()
{
    string outputPath = ArtifactsDir + "MarkdownSaveOptions.ResourceSavingCallback.md";

    Document doc = new Document(MyDir + "Rendering.docx");

    MarkdownSaveOptions saveOptions = new MarkdownSaveOptions();
    saveOptions.ResourceSavingCallback = new ChangeUriPath();

    doc.Save(outputPath, saveOptions);

    DocumentHelper.FindTextInFile(outputPath, "/uri/for/");
}

/// <summary>
/// Class implementing <see cref="IResourceSavingCallback"/>.
/// </summary>
private class ChangeUriPath : IResourceSavingCallback
{
    public void ResourceSaving(ResourceSavingArgs args)
    {
        args.ResourceFileUri = string.Format("/uri/for/{0}", args.ResourceFileName);
    }
}
```

### See Also {#see-also}

* interface [IResourceSavingCallback](../../iresourcesavingcallback/)
* class [MarkdownSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
