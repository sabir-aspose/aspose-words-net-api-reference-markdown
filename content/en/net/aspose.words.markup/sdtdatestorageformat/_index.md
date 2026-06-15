---
title: "SdtDateStorageFormat"
second_title: "Aspose.Words for .NET"
description: "Discover how Aspose.Words.Markup.SdtDateStorageFormat enhances date handling in SDTs, ensuring seamless XML data integration in your documents."
type: docs
url: "/net/aspose.words.markup/sdtdatestorageformat/"
source_url: "https://reference.aspose.com/words/net/aspose.words.markup/sdtdatestorageformat/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:45:03+00:00"
---
## SdtDateStorageFormat enumeration {#sdtdatestorageformat-enumeration}

Specifies how the date for a date SDT is stored/retrieved when the SDT is bound to an XML node in the document’s data store.

```csharp
public enum SdtDateStorageFormat
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Date | `0` | The date value for a date SDT is stored as a date in the standard XML Schema Date format. |
| DateTime | `1` | The date value for a date SDT is stored as a date in the standard XML Schema DateTime format. |
| Text | `2` | The date value for a date SDT is stored as text. |
| Default | `1` | Defaults to DateTime |

## Examples {#examples}

Shows how to prompt the user to enter a date with a structured document tag.

```csharp
Document doc = new Document();

// Insert a structured document tag that prompts the user to enter a date.
// In Microsoft Word, this element is known as a "Date picker content control".
// When we click on the arrow on the right end of this tag in Microsoft Word,
// we will see a pop up in the form of a clickable calendar.
// We can use that popup to select a date that the tag will display.
StructuredDocumentTag sdtDate = new StructuredDocumentTag(doc, SdtType.Date, MarkupLevel.Inline);

// Display the date, according to the Saudi Arabian Arabic locale.
sdtDate.DateDisplayLocale = CultureInfo.GetCultureInfo("ar-SA").LCID;

// Set the format with which to display the date.
sdtDate.DateDisplayFormat = "dd MMMM, yyyy";
sdtDate.DateStorageFormat = SdtDateStorageFormat.DateTime;

// Display the date according to the Hijri calendar.
sdtDate.CalendarType = SdtCalendarType.Hijri;

// Before the user chooses a date in Microsoft Word, the tag will display the text "Click here to enter a date.".
// According to the tag's calendar, set the "FullDate" property to get the tag to display a default date.
sdtDate.FullDate = new DateTime(1440, 10, 20);

DocumentBuilder builder = new DocumentBuilder(doc);
builder.InsertNode(sdtDate);

doc.Save(ArtifactsDir + "StructuredDocumentTag.Date.docx");
```

### See Also {#see-also}

* namespace [Aspose.Words.Markup](../../aspose.words.markup/)
* assembly [Aspose.Words](../../)
