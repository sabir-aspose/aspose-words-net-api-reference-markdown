---
title: "Type"
second_title: "Aspose.Words for .NET"
description: "Discover the PreferredWidth Type property, which defines the measurement unit for preferred width values, enhancing your design precision and flexibility."
type: docs
url: "/net/aspose.words.tables/preferredwidth/type/"
source_url: "https://reference.aspose.com/words/net/aspose.words.tables/preferredwidth/type/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:58:45+00:00"
---
## PreferredWidth.Type property {#preferredwidthtype-property}

Gets the unit of measure used for this preferred width value.

```csharp
public PreferredWidthType Type { get; }
```

## Examples {#examples}

Shows how to verify the preferred width type and value of a table cell.

```csharp
Document doc = new Document(MyDir + "Tables.docx");

Table table = doc.FirstSection.Body.Tables[0];
Cell firstCell = table.FirstRow.FirstCell;

Assert.That(firstCell.CellFormat.PreferredWidth.Type, Is.EqualTo(PreferredWidthType.Percent));
Assert.That(firstCell.CellFormat.PreferredWidth.Value, Is.EqualTo(11.16d));
```

### See Also {#see-also}

* enum [PreferredWidthType](../../preferredwidthtype/)
* class [PreferredWidth](../)
* namespace [Aspose.Words.Tables](../../../aspose.words.tables/)
* assembly [Aspose.Words](../../../)
