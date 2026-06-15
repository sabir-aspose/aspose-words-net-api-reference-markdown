---
title: "UseUmAlQuraCalendar"
second_title: "Aspose.Words for .NET"
description: "Manage your dates effortlessly with FieldPrintDate's UseUmAlQuraCalendar feature. Easily toggle the UmalQura calendar for seamless date handling."
type: docs
url: "/net/aspose.words.fields/fieldprintdate/useumalquracalendar/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldprintdate/useumalquracalendar/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:34:12+00:00"
---
## FieldPrintDate.UseUmAlQuraCalendar property {#fieldprintdateuseumalquracalendar-property}

Gets or sets whether to use the Um-al-Qura calendar.

```csharp
public bool UseUmAlQuraCalendar { get; set; }
```

## Examples {#examples}

Shows read PRINTDATE fields.

```csharp
Document doc = new Document(MyDir + "Field sample - PRINTDATE.docx");

// When a document is printed by a printer or printed as a PDF (but not exported to PDF),
// PRINTDATE fields will display the print operation's date/time.
// If no printing has taken place, these fields will display "0/0/0000".
FieldPrintDate field = (FieldPrintDate)doc.Range.Fields[0];

Assert.That(field.Result, Is.EqualTo("3/25/2020 12:00:00 AM"));
Assert.That(field.GetFieldCode(), Is.EqualTo(" PRINTDATE "));

// Below are three different calendar types according to which the PRINTDATE field
// can display the date and time of the last printing operation.
// 1 -  Islamic Lunar Calendar:
field = (FieldPrintDate)doc.Range.Fields[1];

Assert.That(field.UseLunarCalendar, Is.True);
Assert.That(field.Result, Is.EqualTo("8/1/1441 12:00:00 AM"));
Assert.That(field.GetFieldCode(), Is.EqualTo(" PRINTDATE  \\h"));

field = (FieldPrintDate)doc.Range.Fields[2];

// 2 -  Umm al-Qura calendar:
Assert.That(field.UseUmAlQuraCalendar, Is.True);
Assert.That(field.Result, Is.EqualTo("8/1/1441 12:00:00 AM"));
Assert.That(field.GetFieldCode(), Is.EqualTo(" PRINTDATE  \\u"));

field = (FieldPrintDate)doc.Range.Fields[3];

// 3 -  Indian National Calendar:
Assert.That(field.UseSakaEraCalendar, Is.True);
Assert.That(field.Result, Is.EqualTo("1/5/1942 12:00:00 AM"));
Assert.That(field.GetFieldCode(), Is.EqualTo(" PRINTDATE  \\s"));
```

### See Also {#see-also}

* class [FieldPrintDate](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
