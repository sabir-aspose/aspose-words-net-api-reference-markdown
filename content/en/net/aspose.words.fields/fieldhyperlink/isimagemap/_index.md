---
title: "IsImageMap"
second_title: "Aspose.Words for .NET"
description: "Discover how the FieldHyperlink IsImageMap property enhances your server-side image maps by appending coordinates to hyperlinks for improved functionality."
type: docs
url: "/net/aspose.words.fields/fieldhyperlink/isimagemap/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldhyperlink/isimagemap/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:31:16+00:00"
---
## FieldHyperlink.IsImageMap property {#fieldhyperlinkisimagemap-property}

Gets or sets whether to append coordinates to the hyperlink for a server-side image map.

```csharp
public bool IsImageMap { get; set; }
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
