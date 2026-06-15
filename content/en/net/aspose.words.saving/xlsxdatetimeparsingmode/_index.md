---
title: "XlsxDateTimeParsingMode"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words' XlsxDateTimeParsingMode enum for efficient document text parsing. Easily identify date and time values in your files!"
type: docs
url: "/net/aspose.words.saving/xlsxdatetimeparsingmode/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/xlsxdatetimeparsingmode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:55:17+00:00"
---
## XlsxDateTimeParsingMode enumeration {#xlsxdatetimeparsingmode-enumeration}

Specifies how document text is parsed to identify date and time values.

```csharp
public enum XlsxDateTimeParsingMode
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| UseCurrentLocale | `0` | The datetime format set for the current thread is used first to parse string values. If the parsing fails, other common datetime formats are tried. |
| Auto | `1` | The datetime format used in a document is determined automatically. This may take additional time. |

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

* namespace [Aspose.Words.Saving](../../aspose.words.saving/)
* assembly [Aspose.Words](../../)
