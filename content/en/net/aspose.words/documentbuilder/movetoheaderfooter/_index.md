---
title: "MoveToHeaderFooter"
second_title: "Aspose.Words for .NET"
description: "Effortlessly navigate to headers and footers with the DocumentBuilder MoveToHeaderFooter method, enhancing your document editing efficiency."
type: docs
url: "/net/aspose.words/documentbuilder/movetoheaderfooter/"
source_url: "https://reference.aspose.com/words/net/aspose.words/documentbuilder/movetoheaderfooter/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:06:18+00:00"
---
## DocumentBuilder.MoveToHeaderFooter method {#documentbuildermovetoheaderfooter-method}

Moves the cursor to the beginning of a header or footer in the current section.

```csharp
public void MoveToHeaderFooter(HeaderFooterType headerFooterType)
```

| Parameter | Type | Description |
| --- | --- | --- |
| headerFooterType | HeaderFooterType | Specifies the header or footer to move to. |

## Remarks {#remarks}

After you moved the cursor into a header or footer, you can use the rest of [`DocumentBuilder`](../) methods to modify the contents of the header or footer.

If you want to create headers and footers different for the first page, you need to set [`DifferentFirstPageHeaderFooter`](../../pagesetup/differentfirstpageheaderfooter/).

If you want to create headers and footers different for even and odd pages, you need to set [`OddAndEvenPagesHeaderFooter`](../../pagesetup/oddandevenpagesheaderfooter/).

Use [`MoveToSection`](../movetosection/) to move out of the header into the main text.

## Examples {#examples}

Shows how to create headers and footers in a document using DocumentBuilder.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Specify that we want different headers and footers for first, even and odd pages.
builder.PageSetup.DifferentFirstPageHeaderFooter = true;
builder.PageSetup.OddAndEvenPagesHeaderFooter = true;

// Create the headers, then add three pages to the document to display each header type.
builder.MoveToHeaderFooter(HeaderFooterType.HeaderFirst);
builder.Write("Header for the first page");
builder.MoveToHeaderFooter(HeaderFooterType.HeaderEven);
builder.Write("Header for even pages");
builder.MoveToHeaderFooter(HeaderFooterType.HeaderPrimary);
builder.Write("Header for all other pages");

builder.MoveToSection(0);
builder.Writeln("Page1");
builder.InsertBreak(BreakType.PageBreak);
builder.Writeln("Page2");
builder.InsertBreak(BreakType.PageBreak);
builder.Writeln("Page3");

doc.Save(ArtifactsDir + "DocumentBuilder.HeadersAndFooters.docx");
```

Shows how to insert an image, and use it as a watermark.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Insert the image into the header so that it will be visible on every page.
builder.MoveToHeaderFooter(HeaderFooterType.HeaderPrimary);
Shape shape = builder.InsertImage(ImageDir + "Transparent background logo.png");
shape.WrapType = WrapType.None;
shape.BehindText = true;

// Place the image at the center of the page.
shape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
shape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
shape.Left = (builder.PageSetup.PageWidth - shape.Width) / 2;
shape.Top = (builder.PageSetup.PageHeight - shape.Height) / 2;

doc.Save(ArtifactsDir + "DocumentBuilder.InsertWatermark.docx");
```

### See Also {#see-also}

* enum [HeaderFooterType](../../headerfootertype/)
* class [DocumentBuilder](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
