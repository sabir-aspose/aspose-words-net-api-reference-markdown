---
title: "FieldData"
second_title: "Aspose.Words for .NET"
description: "Unlock custom field data with FieldStart's FieldData property, enhancing your data management and boosting productivity effortlessly."
type: docs
url: "/net/aspose.words.fields/fieldstart/fielddata/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldstart/fielddata/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:34:56+00:00"
---
## FieldStart.FieldData property {#fieldstartfielddata-property}

Gets custom field data which is associated with the field.

```csharp
public byte[] FieldData { get; }
```

## Examples {#examples}

Shows how to get data associated with the field.

```csharp
Document doc = new Document(MyDir + "Field sample - Field with data.docx");

Field field = doc.Range.Fields[2];
Console.WriteLine(Encoding.Default.GetString(field.Start.FieldData));
```

### See Also {#see-also}

* class [FieldStart](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
