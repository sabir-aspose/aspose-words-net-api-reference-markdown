---
title: "Hidden"
second_title: "Aspose.Words for .NET"
description: "Row Hidden property documentation. Control table row visibility in Word documents programmatically with boolean hide/show settings."
type: docs
url: "/net/aspose.words.tables/row/hidden/"
source_url: "https://reference.aspose.com/words/net/aspose.words.tables/row/hidden/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:58:54+00:00"
---
## Row.Hidden property {#rowhidden-property}

Gets or sets a flag indicating whether this row is hidden or not.

```csharp
public bool Hidden { get; set; }
```

## Remarks {#remarks}

Hidden row is not supported for WordML and ODT documents.

## Examples {#examples}

Shows how to hide a table row.

```csharp
Document doc = new Document(MyDir + "Tables.docx");

Row row = doc.FirstSection.Body.Tables[0].FirstRow;
row.Hidden = true;

doc.Save(ArtifactsDir + "Table.HiddenRow.docx");

doc = new Document(ArtifactsDir + "Table.HiddenRow.docx");

row = doc.FirstSection.Body.Tables[0].FirstRow;
Assert.That(row.Hidden, Is.True);

foreach (Cell cell in row.Cells)
{
    foreach (Paragraph para in cell.Paragraphs)
    {
        foreach (Run run in para.Runs)
            Assert.That(run.Font.Hidden, Is.True);
    }
}
```

### See Also {#see-also}

* class [Row](../)
* namespace [Aspose.Words.Tables](../../../aspose.words.tables/)
* assembly [Aspose.Words](../../../)
