---
title: "SaveFormat"
second_title: "Aspose.Words for .NET"
description: "Discover the SvgSaveOptions SaveFormat property to effortlessly save documents in SVG format. Simplify your workflow with optimal file management!"
type: docs
url: "/net/aspose.words.saving/svgsaveoptions/saveformat/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/svgsaveoptions/saveformat/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:45+00:00"
---
## SvgSaveOptions.SaveFormat property {#svgsaveoptionssaveformat-property}

Specifies the format in which the document will be saved if this save options object is used. Can only be Svg.

```csharp
public override SaveFormat SaveFormat { get; set; }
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

* enum [SaveFormat](../../../aspose.words/saveformat/)
* class [SvgSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
