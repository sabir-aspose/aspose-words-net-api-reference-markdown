---
title: "Style"
second_title: "Aspose.Words for .NET"
description: "Discover the ParagraphFormat Style property to easily customize and enhance your document's paragraph styling for improved readability and presentation."
type: docs
url: "/net/aspose.words/paragraphformat/style/"
source_url: "https://reference.aspose.com/words/net/aspose.words/paragraphformat/style/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:13:01+00:00"
---
## ParagraphFormat.Style property {#paragraphformatstyle-property}

Gets or sets the paragraph style applied to this formatting.

```csharp
public Style Style { get; set; }
```

## Examples {#examples}

Shows how to create and use a paragraph style with list formatting.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Create a custom paragraph style.
Style style = doc.Styles.Add(StyleType.Paragraph, "MyStyle1");
style.Font.Size = 24;
style.Font.Name = "Verdana";
style.ParagraphFormat.SpaceAfter = 12;

// Create a list and make sure the paragraphs that use this style will use this list.
style.ListFormat.List = doc.Lists.Add(ListTemplate.BulletDefault);
style.ListFormat.ListLevelNumber = 0;

// Apply the paragraph style to the document builder's current paragraph, and then add some text.
builder.ParagraphFormat.Style = style;
builder.Writeln("Hello World: MyStyle1, bulleted list.");

// Change the document builder's style to one that has no list formatting and write another paragraph.
builder.ParagraphFormat.Style = doc.Styles["Normal"];
builder.Writeln("Hello World: Normal.");

builder.Document.Save(ArtifactsDir + "Styles.ParagraphStyleBulletedList.docx");
```

### See Also {#see-also}

* class [Style](../../style/)
* class [ParagraphFormat](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
