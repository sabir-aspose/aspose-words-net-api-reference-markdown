---
title: "IsLinked"
second_title: "Aspose.Words for .NET"
description: "Optimize your documents with the FieldIncludePicture IsLinked property\u2014control graphic storage to reduce file size and enhance performance."
type: docs
url: "/net/aspose.words.fields/fieldincludepicture/islinked/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldincludepicture/islinked/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:31:54+00:00"
---
## FieldIncludePicture.IsLinked property {#fieldincludepictureislinked-property}

Gets or sets whether to reduce the file size by not storing graphics data with the document.

```csharp
public bool IsLinked { get; set; }
```

## Examples {#examples}

Shows how to insert images using IMPORT and INCLUDEPICTURE fields.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Below are two similar field types that we can use to display images linked from the local file system.
// 1 -  The INCLUDEPICTURE field:
FieldIncludePicture fieldIncludePicture = (FieldIncludePicture)builder.InsertField(FieldType.FieldIncludePicture, true);
fieldIncludePicture.SourceFullName = ImageDir + "Transparent background logo.png";

Assert.That(Regex.Match(fieldIncludePicture.GetFieldCode(), " INCLUDEPICTURE  .*").Success, Is.True);

// Apply the PNG32.FLT filter.
fieldIncludePicture.GraphicFilter = "PNG32";
fieldIncludePicture.IsLinked = true;
fieldIncludePicture.ResizeHorizontally = true;
fieldIncludePicture.ResizeVertically = true;

// 2 -  The IMPORT field:
FieldImport fieldImport = (FieldImport)builder.InsertField(FieldType.FieldImport, true);
fieldImport.SourceFullName = ImageDir + "Transparent background logo.png";
fieldImport.GraphicFilter = "PNG32";
fieldImport.IsLinked = true;

Assert.That(Regex.Match(fieldImport.GetFieldCode(), " IMPORT  .* \\\\c PNG32 \\\\d").Success, Is.True);

doc.UpdateFields();
doc.Save(ArtifactsDir + "Field.IMPORT.INCLUDEPICTURE.docx");
```

### See Also {#see-also}

* class [FieldIncludePicture](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
