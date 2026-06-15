---
title: "ExportEmbeddedImages"
second_title: "Aspose.Words for .NET"
description: "Discover how the SvgSaveOptions ExportEmbeddedImages property lets you embed images in SVG files as base64, enhancing portability while managing file size."
type: docs
url: "/net/aspose.words.saving/svgsaveoptions/exportembeddedimages/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/svgsaveoptions/exportembeddedimages/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:39+00:00"
---
## SvgSaveOptions.ExportEmbeddedImages property {#svgsaveoptionsexportembeddedimages-property}

Specifies whether images should be embedded into the SVG document as base64. Be aware that activating this option can lead to a significant increase in the size of the output SVG file.

```csharp
public bool ExportEmbeddedImages { get; set; }
```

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
