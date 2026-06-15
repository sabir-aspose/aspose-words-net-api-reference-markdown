---
title: "SectionMode"
second_title: "Aspose.Words for .NET"
description: "Discover how the XlsxSaveOptions SectionMode property optimizes section handling for XLSX exports, ensuring seamless document management and multiple worksheets."
type: docs
url: "/net/aspose.words.saving/xlsxsaveoptions/sectionmode/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/xlsxsaveoptions/sectionmode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:55:22+00:00"
---
## XlsxSaveOptions.SectionMode property {#xlsxsaveoptionssectionmode-property}

Gets or sets the way how sections are handled when saving to the output XLSX document. The default value is MultipleWorksheets.

```csharp
public XlsxSectionMode SectionMode { get; set; }
```

## Examples {#examples}

Shows how to save document as a separate worksheets.

```csharp
Document doc = new Document(MyDir + "Big document.docx");

// Each section of a document will be created as a separate worksheet.
// Use 'SingleWorksheet' to display all document on one worksheet.
XlsxSaveOptions xlsxSaveOptions = new XlsxSaveOptions();
xlsxSaveOptions.SectionMode = XlsxSectionMode.MultipleWorksheets;

doc.Save(ArtifactsDir + "XlsxSaveOptions.SelectionMode.xlsx", xlsxSaveOptions);
```

### See Also {#see-also}

* enum [XlsxSectionMode](../../xlsxsectionmode/)
* class [XlsxSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
