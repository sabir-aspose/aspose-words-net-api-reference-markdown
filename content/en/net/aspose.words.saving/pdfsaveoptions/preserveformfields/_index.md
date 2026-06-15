---
title: "PreserveFormFields"
second_title: "Aspose.Words for .NET"
description: "Discover how PdfSaveOptions' PreserveFormFields property retains Microsoft Word form fields in PDFs or converts them to text. Enhance your document quality!"
type: docs
url: "/net/aspose.words.saving/pdfsaveoptions/preserveformfields/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/pdfsaveoptions/preserveformfields/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:53:59+00:00"
---
## PdfSaveOptions.PreserveFormFields property {#pdfsaveoptionspreserveformfields-property}

Specifies whether to preserve Microsoft Word form fields as form fields in PDF or convert them to text. Default is `false`.

```csharp
public bool PreserveFormFields { get; set; }
```

## Remarks {#remarks}

Microsoft Word form fields include text input, drop down and check box controls.

When set to `false`, these fields will be exported as text to PDF. When set to `true`, these fields will be exported as PDF form fields.

When exporting form fields to PDF as form fields, some formatting loss might occur because PDF form fields do not support all features of Microsoft Word form fields.

Also, the output size depends on the content size because editable forms in Microsoft Word are inline objects.

## Examples {#examples}

Shows how to save a document to the PDF format using the Save method and the PdfSaveOptions class.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Write("Please select a fruit: ");

// Insert a combo box which will allow a user to choose an option from a collection of strings.
builder.InsertComboBox("MyComboBox", new[] { "Apple", "Banana", "Cherry" }, 0);

// Create a "PdfSaveOptions" object that we can pass to the document's "Save" method
// to modify how that method converts the document to .PDF.
PdfSaveOptions pdfOptions = new PdfSaveOptions();

// Set the "PreserveFormFields" property to "true" to save form fields as interactive objects in the output PDF.
// Set the "PreserveFormFields" property to "false" to freeze all form fields in the document at
// their current values and display them as plain text in the output PDF.
pdfOptions.PreserveFormFields = preserveFormFields;

doc.Save(ArtifactsDir + "PdfSaveOptions.PreserveFormFields.pdf", pdfOptions);
```

### See Also {#see-also}

* class [PdfSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
