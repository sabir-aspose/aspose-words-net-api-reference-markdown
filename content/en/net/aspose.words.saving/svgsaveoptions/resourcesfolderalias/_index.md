---
title: "ResourcesFolderAlias"
second_title: "Aspose.Words for .NET"
description: "Discover the SvgSaveOptions ResourcesFolderAlias property to customize image URIs in SVG documents. Enhance your SVG output with flexible folder naming!"
type: docs
url: "/net/aspose.words.saving/svgsaveoptions/resourcesfolderalias/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/svgsaveoptions/resourcesfolderalias/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:44+00:00"
---
## SvgSaveOptions.ResourcesFolderAlias property {#svgsaveoptionsresourcesfolderalias-property}

Specifies the name of the folder used to construct image URIs written into an SVG document. Default is `null`.

```csharp
public string ResourcesFolderAlias { get; set; }
```

## Remarks {#remarks}

When you save a [`Document`](../../../aspose.words/document/) in SVG format, Aspose.Words needs to save all images embedded in the document as standalone files. [`ResourcesFolder`](../resourcesfolder/) allows you to specify where the images will be saved and `ResourcesFolderAlias` allows to specify how the image URIs will be constructed.

## Examples {#examples}

Shows how to manipulate and print the URIs of linked resources created while converting a document to .svg.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");

SvgSaveOptions options = new SvgSaveOptions
{
    SaveFormat = SaveFormat.Svg,
    ExportEmbeddedImages = false,
    ResourcesFolder = ArtifactsDir + "SvgResourceFolder",
    ResourcesFolderAlias = ArtifactsDir + "SvgResourceFolderAlias",
    ShowPageBorder = false,

    ResourceSavingCallback = new ResourceUriPrinter()
};

Directory.CreateDirectory(options.ResourcesFolderAlias);

doc.Save(ArtifactsDir + "SvgSaveOptions.SvgResourceFolder.svg", options);
```

Shows how to manipulate and print the URIs of linked resources created while converting a document to .svg (ResourceUriPrinter).

```csharp
/// <summary>
/// Counts and prints URIs of resources contained by as they are converted to .svg.
/// </summary>
private class ResourceUriPrinter : IResourceSavingCallback
{
    void IResourceSavingCallback.ResourceSaving(ResourceSavingArgs args)
    {
        Console.WriteLine($"Resource #{++mSavedResourceCount} \"{args.ResourceFileName}\"");
        Console.WriteLine("\t" + args.ResourceFileUri);
    }

    private int mSavedResourceCount;
}
```

### See Also {#see-also}

* class [SvgSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
