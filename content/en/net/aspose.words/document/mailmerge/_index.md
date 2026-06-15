---
title: "MailMerge"
second_title: "Aspose.Words for .NET"
description: "Unlock seamless document automation with the MailMerge object, enhancing your workflow by simplifying mail merge tasks effortlessly."
type: docs
url: "/net/aspose.words/document/mailmerge/"
source_url: "https://reference.aspose.com/words/net/aspose.words/document/mailmerge/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:04:39+00:00"
---
## Document.MailMerge property {#documentmailmerge-property}

Returns a [`MailMerge`](../../../aspose.words.mailmerging/mailmerge/) object that represents the mail merge functionality for the document.

```csharp
public MailMerge MailMerge { get; }
```

## Examples {#examples}

Shows how to execute a mail merge with data from a DataTable.

```csharp
DataTable table = new DataTable("Test");
table.Columns.Add("CustomerName");
table.Columns.Add("Address");
table.Rows.Add(new object[] { "Thomas Hardy", "120 Hanover Sq., London" });
table.Rows.Add(new object[] { "Paolo Accorti", "Via Monte Bianco 34, Torino" });

// Below are two ways of using a DataTable as the data source for a mail merge.
// 1 -  Use the entire table for the mail merge to create one output mail merge document for every row in the table:
Document doc = CreateSourceDocExecuteDataTable();

doc.MailMerge.Execute(table);

doc.Save(ArtifactsDir + "MailMerge.ExecuteDataTable.WholeTable.docx");

// 2 -  Use one row of the table to create one output mail merge document:
doc = CreateSourceDocExecuteDataTable();

doc.MailMerge.Execute(table.Rows[1]);

doc.Save(ArtifactsDir + "MailMerge.ExecuteDataTable.OneRow.docx");
```

Shows how to execute a mail merge with data from a DataTable (CreateSourceDocExecuteDataTable).

```csharp
/// <summary>
/// Creates a mail merge source document.
/// </summary>
private static Document CreateSourceDocExecuteDataTable()
{
    Document doc = new Document();
    DocumentBuilder builder = new DocumentBuilder(doc);

    builder.InsertField(" MERGEFIELD CustomerName ");
    builder.InsertParagraph();
    builder.InsertField(" MERGEFIELD Address ");

    return doc;
}
```

### See Also {#see-also}

* class [MailMerge](../../../aspose.words.mailmerging/mailmerge/)
* class [Document](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
