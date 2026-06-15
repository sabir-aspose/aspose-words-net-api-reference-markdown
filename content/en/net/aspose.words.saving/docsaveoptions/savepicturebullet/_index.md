---
title: "SavePictureBullet"
second_title: "Aspose.Words for .NET"
description: "Discover how the DocSaveOptions SavePictureBullet property enhances your document output. Control PictureBullet data saving effortlessly for optimal results."
type: docs
url: "/net/aspose.words.saving/docsaveoptions/savepicturebullet/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/docsaveoptions/savepicturebullet/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:49:52+00:00"
---
## DocSaveOptions.SavePictureBullet property {#docsaveoptionssavepicturebullet-property}

When `false`, PictureBullet data is not saved to output document. Default value is `true`.

```csharp
public bool SavePictureBullet { get; set; }
```

## Remarks {#remarks}

This option is provided for Word 97, which cannot work correctly with PictureBullet data. To remove PictureBullet data, set the option to “false”.

## Examples {#examples}

Shows how to omit PictureBullet data from the document when saving.

```csharp
Document doc = new Document(MyDir + "Image bullet points.docx");
// Some word processors, such as Microsoft Word 97, are incompatible with PictureBullet data.
// By setting a flag in the SaveOptions object,
// we can convert all image bullet points to ordinary bullet points while saving.
DocSaveOptions saveOptions = new DocSaveOptions(SaveFormat.Doc);
saveOptions.SavePictureBullet = false;

doc.Save(ArtifactsDir + "DocSaveOptions.PictureBullets.doc", saveOptions);
```

### See Also {#see-also}

* class [DocSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
