---
title: "ScreenTip"
second_title: "Aspose.Words for .NET"
description: "Discover the FieldHyperlink ScreenTip property to customize your hyperlink text, enhancing user experience and engagement. Optimize your links today!"
type: docs
url: "/net/aspose.words.fields/fieldhyperlink/screentip/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldhyperlink/screentip/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:31:18+00:00"
---
## FieldHyperlink.ScreenTip property {#fieldhyperlinkscreentip-property}

Gets or sets the ScreenTip text for the hyperlink.

```csharp
public string ScreenTip { get; set; }
```

## Examples {#examples}

Shows how to use HYPERLINK fields to link to documents in the local file system.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

FieldHyperlink field = (FieldHyperlink)builder.InsertField(FieldType.FieldHyperlink, true);

// When we click this HYPERLINK field in Microsoft Word,
// it will open the linked document and then place the cursor at the specified bookmark.
field.Address = MyDir + "Bookmarks.docx";
field.SubAddress = "MyBookmark3";
field.ScreenTip = "Open " + field.Address + " on bookmark " + field.SubAddress + " in a new window";

builder.Writeln();

// When we click this HYPERLINK field in Microsoft Word,
// it will open the linked document, and automatically scroll down to the specified iframe.
field = (FieldHyperlink)builder.InsertField(FieldType.FieldHyperlink, true);
field.Address = MyDir + "Iframes.html";
field.ScreenTip = "Open " + field.Address;
field.Target = "iframe_3";
field.OpenInNewWindow = true;
field.IsImageMap = false;

doc.UpdateFields();
doc.Save(ArtifactsDir + "Field.HYPERLINK.docx");
```

### See Also {#see-also}

* class [FieldHyperlink](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
