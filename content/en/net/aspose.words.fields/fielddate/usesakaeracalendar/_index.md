---
title: "UseSakaEraCalendar"
second_title: "Aspose.Words for .NET"
description: "Discover how FieldDate enhances your projects with Saka Era calendar support. Easily set or adjust your date formats for seamless integration."
type: docs
url: "/net/aspose.words.fields/fielddate/usesakaeracalendar/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fielddate/usesakaeracalendar/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:29:38+00:00"
---
## FieldDate.UseSakaEraCalendar property {#fielddateusesakaeracalendar-property}

Gets or sets whether to use the Saka Era calendar.

```csharp
public bool UseSakaEraCalendar { get; set; }
```

## Examples {#examples}

Shows how to use DATE fields to display dates according to different kinds of calendars.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// If we want the text in the document always to display the correct date, we can use a DATE field.
// Below are three types of cultural calendars that a DATE field can use to display a date.
// 1 -  Islamic Lunar Calendar:
FieldDate field = (FieldDate)builder.InsertField(FieldType.FieldDate, true);
field.UseLunarCalendar = true;
Assert.That(field.GetFieldCode(), Is.EqualTo(" DATE  \\h"));
builder.Writeln();

// 2 -  Umm al-Qura calendar:
field = (FieldDate)builder.InsertField(FieldType.FieldDate, true);
field.UseUmAlQuraCalendar = true;
Assert.That(field.GetFieldCode(), Is.EqualTo(" DATE  \\u"));
builder.Writeln();

// 3 -  Indian National Calendar:
field = (FieldDate)builder.InsertField(FieldType.FieldDate, true);
field.UseSakaEraCalendar = true;
Assert.That(field.GetFieldCode(), Is.EqualTo(" DATE  \\s"));
builder.Writeln();

// Insert a DATE field and set its calendar type to the one last used by the host application.
// In Microsoft Word, the type will be the most recently used in the Insert -> Text -> Date and Time dialog box.
field = (FieldDate)builder.InsertField(FieldType.FieldDate, true);
field.UseLastFormat = true;
Assert.That(field.GetFieldCode(), Is.EqualTo(" DATE  \\l"));
builder.Writeln();

doc.UpdateFields();
doc.Save(ArtifactsDir + "Field.DATE.docx");
```

### See Also {#see-also}

* class [FieldDate](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
