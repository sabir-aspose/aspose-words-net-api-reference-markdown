---
title: "DateTimeParsingMode"
second_title: "Aspose.Words for .NET"
description: "Discover XlsxSaveOptions' DateTimeParsingMode property to customize how your document parses dates and times, ensuring accurate data interpretation."
type: docs
url: "/net/aspose.words.saving/xlsxsaveoptions/datetimeparsingmode/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/xlsxsaveoptions/datetimeparsingmode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:55:20+00:00"
---
## XlsxSaveOptions.DateTimeParsingMode property {#xlsxsaveoptionsdatetimeparsingmode-property}

Gets or sets the mode that specifies how document text is parsed to identify date and time values. The default value is UseCurrentLocale.

```csharp
public XlsxDateTimeParsingMode DateTimeParsingMode { get; set; }
```

## Examples {#examples}

Shows how to specify autodetection of the date time format.

```csharp
Document doc = new Document(MyDir + "Xlsx DateTime.docx");

XlsxSaveOptions saveOptions = new XlsxSaveOptions();
// Specify using datetime format autodetection.
saveOptions.DateTimeParsingMode = XlsxDateTimeParsingMode.Auto;

doc.Save(ArtifactsDir + "XlsxSaveOptions.DateTimeParsingMode.xlsx", saveOptions);
```

### See Also {#see-also}

* enum [XlsxDateTimeParsingMode](../../xlsxdatetimeparsingmode/)
* class [XlsxSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
