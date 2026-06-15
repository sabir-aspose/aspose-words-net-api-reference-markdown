---
title: "MailMergeCallback"
second_title: "Aspose.Words for .NET"
description: "Optimize your mail merge with the MailMergeCallback property. Effortlessly manage events for seamless document automation and enhanced efficiency."
type: docs
url: "/net/aspose.words.mailmerging/mailmerge/mailmergecallback/"
source_url: "https://reference.aspose.com/words/net/aspose.words.mailmerging/mailmerge/mailmergecallback/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:43:31+00:00"
---
## MailMerge.MailMergeCallback property {#mailmergemailmergecallback-property}

Allows to handle particular events during mail merge.

```csharp
public IMailMergeCallback MailMergeCallback { get; set; }
```

## Examples {#examples}

Shows how to define custom logic for handling events during mail merge.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Insert two mail merge tags referencing two columns in a data source.
builder.Write("{{FirstName}}");
builder.Write("{{LastName}}");

// Create a data source that only contains one of the columns that our merge tags reference.
DataTable table = new DataTable("Test");
table.Columns.Add("FirstName");
table.Rows.Add("John");
table.Rows.Add("Jane");

// Configure our mail merge to use alternative mail merge tags.
doc.MailMerge.UseNonMergeFields = true;

// Then, ensure that the mail merge will convert tags, such as our "LastName" tag,
// into MERGEFIELDs in the merge documents.
doc.MailMerge.PreserveUnusedTags = false;

MailMergeTagReplacementCounter counter = new MailMergeTagReplacementCounter();
doc.MailMerge.MailMergeCallback = counter;
doc.MailMerge.Execute(table);

Assert.That(counter.TagsReplacedCount, Is.EqualTo(1));
```

Shows how to define custom logic for handling events during mail merge (MailMergeTagReplacementCounter).

```csharp
/// <summary>
/// Counts the number of times a mail merge replaces mail merge tags that it could not fill with data with MERGEFIELDs.
/// </summary>
private class MailMergeTagReplacementCounter : IMailMergeCallback
{
    public void TagsReplaced()
    {
        TagsReplacedCount++;
    }

    public int TagsReplacedCount { get; private set; }
}
```

### See Also {#see-also}

* interface [IMailMergeCallback](../../imailmergecallback/)
* class [MailMerge](../)
* namespace [Aspose.Words.MailMerging](../../../aspose.words.mailmerging/)
* assembly [Aspose.Words](../../../)
