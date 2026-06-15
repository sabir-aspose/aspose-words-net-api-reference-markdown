---
title: "DeletePictureBullet"
second_title: "Aspose.Words for .NET"
description: "Effortlessly remove picture bullets from your current list level with the ListLevel DeletePictureBullet method. Simplify your document formatting today!"
type: docs
url: "/net/aspose.words.lists/listlevel/deletepicturebullet/"
source_url: "https://reference.aspose.com/words/net/aspose.words.lists/listlevel/deletepicturebullet/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:40:19+00:00"
---
## ListLevel.DeletePictureBullet method {#listleveldeletepicturebullet-method}

Deletes picture bullet for the current list level.

```csharp
public void DeletePictureBullet()
```

## Remarks {#remarks}

Default bullet will be shown after deleting.

## Examples {#examples}

Shows how to set a custom image icon for list item labels.

```csharp
Document doc = new Document();

List docList = doc.Lists.Add(ListTemplate.BulletCircle);

// Create a picture bullet for the current list level, and set an image from a local file system
// as the icon that the bullets for this list level will display.
docList.ListLevels[0].CreatePictureBullet();
docList.ListLevels[0].ImageData.SetImage(ImageDir + "Logo icon.ico");

Assert.That(docList.ListLevels[0].ImageData.HasImage, Is.True);

DocumentBuilder builder = new DocumentBuilder(doc);

builder.ListFormat.List = docList;
builder.Writeln("Hello world!");
builder.Write("Hello again!");

doc.Save(ArtifactsDir + "Lists.CreatePictureBullet.docx");

docList.ListLevels[0].DeletePictureBullet();

Assert.That(docList.ListLevels[0].ImageData, Is.Null);
```

### See Also {#see-also}

* class [ListLevel](../)
* namespace [Aspose.Words.Lists](../../../aspose.words.lists/)
* assembly [Aspose.Words](../../../)
