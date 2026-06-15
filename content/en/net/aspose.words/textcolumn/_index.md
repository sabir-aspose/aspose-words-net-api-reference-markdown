---
title: "TextColumn"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.TextColumn class for managing text columns in your documents. Easily access and customize each column in your text section."
type: docs
url: "/net/aspose.words/textcolumn/"
source_url: "https://reference.aspose.com/words/net/aspose.words/textcolumn/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:15:52+00:00"
---
## TextColumn class {#textcolumn-class}

Represents a single text column. `TextColumn` is a member of the [`TextColumnCollection`](../textcolumncollection/) collection. The `TextColumn` collection includes all the columns in a section of a document.

To learn more, visit the [Working with Sections](https://docs.aspose.com/words/net/working-with-sections/) documentation article.

```csharp
public class TextColumn
```

## Properties {#properties}

| Name | Description |
| --- | --- |
| [SpaceAfter](../../aspose.words/textcolumn/spaceafter/) { get; set; } | Gets or sets the space between this column and the next column in points. Not required for the last column. |
| [Width](../../aspose.words/textcolumn/width/) { get; set; } | Gets or sets the width of the text column in points. |

## Remarks {#remarks}

`TextColumn` objects are only used to specify columns with custom width and spacing. If you want the columns in the document to be of equal width, set TextColumns.[`EvenlySpaced`](../textcolumncollection/evenlyspaced/) to `true`.

When a new `TextColumn` is created it has its width and spacing set to zero.

## Examples {#examples}

Shows how to create unevenly spaced columns.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
PageSetup pageSetup = builder.PageSetup;

TextColumnCollection columns = pageSetup.TextColumns;
columns.EvenlySpaced = false;
columns.SetCount(2);

// Determine the amount of room that we have available for arranging columns.
double contentWidth = pageSetup.PageWidth - pageSetup.LeftMargin - pageSetup.RightMargin;

Assert.That(contentWidth, Is.EqualTo(470.30d).Within(0.01d));

// Set the first column to be narrow.
TextColumn column = columns[0];
column.Width = 100;
column.SpaceAfter = 20;

// Set the second column to take the rest of the space available within the margins of the page.
column = columns[1];
column.Width = contentWidth - column.Width - column.SpaceAfter;

builder.Writeln("Narrow column 1.");
builder.InsertBreak(BreakType.ColumnBreak);
builder.Writeln("Wide column 2.");

doc.Save(ArtifactsDir + "PageSetup.CustomColumnWidth.docx");
```

### See Also {#see-also}

* namespace [Aspose.Words](../../aspose.words/)
* assembly [Aspose.Words](../../)
