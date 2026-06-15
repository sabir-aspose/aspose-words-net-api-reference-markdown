---
title: "DuplicateStyle"
second_title: "Aspose.Words for .NET"
description: "Optimize your documents with CleanupOptions DuplicateStyle property\u2014easily remove duplicate styles for cleaner, more efficient formatting. Default is false."
type: docs
url: "/net/aspose.words/cleanupoptions/duplicatestyle/"
source_url: "https://reference.aspose.com/words/net/aspose.words/cleanupoptions/duplicatestyle/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:02:09+00:00"
---
## CleanupOptions.DuplicateStyle property {#cleanupoptionsduplicatestyle-property}

Gets/sets a flag indicating whether duplicate styles should be removed from document. Default value is `false`.

```csharp
public bool DuplicateStyle { get; set; }
```

## Examples {#examples}

Shows how to remove duplicated styles from the document.

```csharp
Document doc = new Document();

// Add two styles to the document with identical properties,
// but different names. The second style is considered a duplicate of the first.
Style myStyle = doc.Styles.Add(StyleType.Paragraph, "MyStyle1");
myStyle.Font.Size = 14;
myStyle.Font.Name = "Courier New";
myStyle.Font.Color = Color.Blue;

Style duplicateStyle = doc.Styles.Add(StyleType.Paragraph, "MyStyle2");
duplicateStyle.Font.Size = 14;
duplicateStyle.Font.Name = "Courier New";
duplicateStyle.Font.Color = Color.Blue;

Assert.That(doc.Styles.Count, Is.EqualTo(6));

// Apply both styles to different paragraphs within the document.
DocumentBuilder builder = new DocumentBuilder(doc);
builder.ParagraphFormat.StyleName = myStyle.Name;
builder.Writeln("Hello world!");

builder.ParagraphFormat.StyleName = duplicateStyle.Name;
builder.Writeln("Hello again!");

ParagraphCollection paragraphs = doc.FirstSection.Body.Paragraphs;

Assert.That(paragraphs[0].ParagraphFormat.Style, Is.EqualTo(myStyle));
Assert.That(paragraphs[1].ParagraphFormat.Style, Is.EqualTo(duplicateStyle));

// Configure a CleanOptions object, then call the Cleanup method to substitute all duplicate styles
// with the original and remove the duplicates from the document.
CleanupOptions cleanupOptions = new CleanupOptions { DuplicateStyle = true };

doc.Cleanup(cleanupOptions);

Assert.That(doc.Styles.Count, Is.EqualTo(5));
Assert.That(paragraphs[0].ParagraphFormat.Style, Is.EqualTo(myStyle));
Assert.That(paragraphs[1].ParagraphFormat.Style, Is.EqualTo(myStyle));
```

### See Also {#see-also}

* class [CleanupOptions](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
