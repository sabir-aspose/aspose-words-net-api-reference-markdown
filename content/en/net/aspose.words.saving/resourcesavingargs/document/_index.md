---
title: "Document"
second_title: "Aspose.Words for .NET"
description: "Discover the ResourceSavingArgs Document property to access the current document object being saved, enhancing your workflow efficiency."
type: docs
url: "/net/aspose.words.saving/resourcesavingargs/document/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/resourcesavingargs/document/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:10+00:00"
---
## ResourceSavingArgs.Document property {#resourcesavingargsdocument-property}

Gets the document object that is currently being saved.

```csharp
public Document Document { get; }
```

## Examples {#examples}

Shows how to use a callback to track external resources created while converting a document to HTML.

```csharp
Document doc = new Document(MyDir + "Bullet points with alternative font.docx");

FontSavingCallback callback = new FontSavingCallback();

HtmlFixedSaveOptions saveOptions = new HtmlFixedSaveOptions
{
    ResourceSavingCallback = callback
};

doc.Save(ArtifactsDir + "HtmlFixedSaveOptions.UsingMachineFonts.html", saveOptions);

Console.WriteLine(callback.GetText());
```

Shows how to use a callback to track external resources created while converting a document to HTML (FontSavingCallback).

```csharp
private class FontSavingCallback : IResourceSavingCallback
{
    /// <summary>
    /// Called when Aspose.Words saves an external resource to fixed page HTML or SVG.
    /// </summary>
    public void ResourceSaving(ResourceSavingArgs args)
    {
        mText.AppendLine($"Original document URI:\t{args.Document.OriginalFileName}");
        mText.AppendLine($"Resource being saved:\t{args.ResourceFileName}");
        mText.AppendLine($"Full uri after saving:\t{args.ResourceFileUri}\n");
    }

    public string GetText()
    {
        return mText.ToString();
    }

    private readonly StringBuilder mText = new StringBuilder();
}
```

### See Also {#see-also}

* class [Document](../../../aspose.words/document/)
* class [ResourceSavingArgs](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
