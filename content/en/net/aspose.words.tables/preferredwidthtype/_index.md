---
title: "PreferredWidthType"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words.Tables.PreferredWidthType enum. Easily define table and cell width measurements for precise document formatting."
type: docs
url: "/net/aspose.words.tables/preferredwidthtype/"
source_url: "https://reference.aspose.com/words/net/aspose.words.tables/preferredwidthtype/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:58:46+00:00"
---
## PreferredWidthType enumeration {#preferredwidthtype-enumeration}

Specifies the unit of measurement for the preferred width of a table or cell.

```csharp
public enum PreferredWidthType
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Auto | `1` | The preferred width is not specified. The actual width of the table or cell is either specified using the explicit width or will be determined automatically by the table layout algorithm when the table is displayed, depending on the table auto fit setting. |
| Percent | `2` | Measure the current item width using a specified percentage. |
| Points | `3` | Measure the current item width using a specified number of points (1/72 inch). |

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

* class [PreferredWidth](../preferredwidth/)
* namespace [Aspose.Words.Tables](../../aspose.words.tables/)
* assembly [Aspose.Words](../../)
