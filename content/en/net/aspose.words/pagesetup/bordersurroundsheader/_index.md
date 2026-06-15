---
title: "BorderSurroundsHeader"
second_title: "Aspose.Words for .NET"
description: "Discover the PageSetup BorderSurroundsHeader property to customize your page borders. Control header inclusion for a polished document layout."
type: docs
url: "/net/aspose.words/pagesetup/bordersurroundsheader/"
source_url: "https://reference.aspose.com/words/net/aspose.words/pagesetup/bordersurroundsheader/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:11:23+00:00"
---
## PageSetup.BorderSurroundsHeader property {#pagesetupbordersurroundsheader-property}

Specifies whether the page border includes or excludes the header.

```csharp
public bool BorderSurroundsHeader { get; set; }
```

## Remarks {#remarks}

Note, changing this property affects all sections in the document.

## Examples {#examples}

Shows how to apply a border to the page and header/footer.

```csharp
Document doc = new Document();

DocumentBuilder builder = new DocumentBuilder(doc);
builder.Writeln("Hello world! This is the main body text.");
builder.MoveToHeaderFooter(HeaderFooterType.HeaderPrimary);
builder.Write("This is the header.");
builder.MoveToHeaderFooter(HeaderFooterType.FooterPrimary);
builder.Write("This is the footer.");
builder.MoveToDocumentEnd();

// Insert a blue double-line border.
PageSetup pageSetup = doc.Sections[0].PageSetup;
pageSetup.Borders.LineStyle = LineStyle.Double;
pageSetup.Borders.Color = Color.Blue;

// A section's PageSetup object has "BorderSurroundsHeader" and "BorderSurroundsFooter" flags that determine
// whether a page border surrounds the main body text, also includes the header or footer, respectively.
// Set the "BorderSurroundsHeader" flag to "true" to surround the header with our border,
// and then set the "BorderSurroundsFooter" flag to leave the footer outside of the border.
pageSetup.BorderSurroundsHeader = true;
pageSetup.BorderSurroundsFooter = false;

doc.Save(ArtifactsDir + "PageSetup.PageBorder.docx");
```

### See Also {#see-also}

* class [PageSetup](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
