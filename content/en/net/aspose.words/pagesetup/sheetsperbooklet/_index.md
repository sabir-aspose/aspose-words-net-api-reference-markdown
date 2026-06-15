---
title: "SheetsPerBooklet"
second_title: "Aspose.Words for .NET"
description: "Discover the PageSetup SheetsPerBooklet property to easily manage booklet page counts, enhancing your document layout and printing efficiency."
type: docs
url: "/net/aspose.words/pagesetup/sheetsperbooklet/"
source_url: "https://reference.aspose.com/words/net/aspose.words/pagesetup/sheetsperbooklet/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:11:53+00:00"
---
## PageSetup.SheetsPerBooklet property {#pagesetupsheetsperbooklet-property}

Returns or sets the number of pages to be included in each booklet.

```csharp
public int SheetsPerBooklet { get; set; }
```

## Examples {#examples}

Shows how to configure a document that can be printed as a book fold.

```csharp
Document doc = new Document();

// Insert text that spans 16 pages.
DocumentBuilder builder = new DocumentBuilder(doc);
builder.Writeln("My Booklet:");

for (int i = 0; i < 15; i++)
{
    builder.InsertBreak(BreakType.PageBreak);
    builder.Write($"Booklet face #{i}");
}

// Configure the first section's "PageSetup" property to print the document in the form of a book fold.
// When we print this document on both sides, we can take the pages to stack them
// and fold them all down the middle at once. The contents of the document will line up into a book fold.
PageSetup pageSetup = doc.Sections[0].PageSetup;
pageSetup.MultiplePages = MultiplePagesType.BookFoldPrinting;

// We can only specify the number of sheets in multiples of 4.
pageSetup.SheetsPerBooklet = 4;

doc.Save(ArtifactsDir + "PageSetup.Booklet.docx");
```

### See Also {#see-also}

* class [PageSetup](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
