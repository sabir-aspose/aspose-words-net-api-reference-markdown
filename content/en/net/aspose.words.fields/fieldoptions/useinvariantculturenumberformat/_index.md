---
title: "UseInvariantCultureNumberFormat"
second_title: "Aspose.Words for .NET"
description: "Discover the FieldOptions UseInvariantCultureNumberFormat property to easily manage number formatting with invariant culture for consistent data handling."
type: docs
url: "/net/aspose.words.fields/fieldoptions/useinvariantculturenumberformat/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldoptions/useinvariantculturenumberformat/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:33:56+00:00"
---
## FieldOptions.UseInvariantCultureNumberFormat property {#fieldoptionsuseinvariantculturenumberformat-property}

Gets or sets the value indicating that number format is parsed using invariant culture or not

```csharp
public bool UseInvariantCultureNumberFormat { get; set; }
```

## Remarks {#remarks}

When this property is set to `true`, number format is taken from an invariant culture.

When this property is set to `false`, number format is taken from the current thread’s culture.

The default value is `false`.

## Examples {#examples}

Shows how to format numbers according to the invariant culture.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Thread.CurrentThread.CurrentCulture = new CultureInfo("de-DE");
Field field = builder.InsertField(" = 1234567,89 \\# $#,###,###.##");
field.Update();

// Sometimes, fields may not format their numbers correctly under certain cultures. 
Assert.That(doc.FieldOptions.UseInvariantCultureNumberFormat, Is.False);
Assert.That(field.Result, Is.EqualTo("$1.234.567,89 ,     "));

// To fix this, we could change the culture for the entire thread.
// Another way to fix this is to set this flag,
// which gets all fields to use the invariant culture when formatting numbers.
// This way allows us to avoid changing the culture for the entire thread.
doc.FieldOptions.UseInvariantCultureNumberFormat = true;
field.Update();
Assert.That(field.Result, Is.EqualTo("$1.234.567,89"));
```

### See Also {#see-also}

* class [FieldOptions](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
