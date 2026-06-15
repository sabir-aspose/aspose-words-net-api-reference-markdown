---
title: "MailMergeOptions"
second_title: "Aspose.Words for .NET"
description: "Discover the MailMergeContext MailMergeOptions feature to streamline your document automation and enhance your workflow efficiency effortlessly."
type: docs
url: "/net/aspose.words.lowcode/mailmergercontext/mailmergeoptions/"
source_url: "https://reference.aspose.com/words/net/aspose.words.lowcode/mailmergercontext/mailmergeoptions/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:42:06+00:00"
---
## MailMergerContext.MailMergeOptions property {#mailmergercontextmailmergeoptions-property}

Mail merge options.

```csharp
public MailMergeOptions MailMergeOptions { get; }
```

## Examples {#examples}

Shows how to do mail merge operation for a single record using context.

```csharp
// There is a several ways to do mail merge operation:
string doc = MyDir + "Mail merge.doc";

string[] fieldNames = new string[] { "FirstName", "Location", "SpecialCharsInName()" };
string[] fieldValues = new string[] { "James Bond", "London", "Classified" };

MailMergerContext mailMergerContext = new MailMergerContext();
mailMergerContext.SetSimpleDataSource(fieldNames, fieldValues);
mailMergerContext.MailMergeOptions.TrimWhitespaces = true;

MailMerger.Create(mailMergerContext)
    .From(doc)
    .To(ArtifactsDir + "LowCode.MailMergeContext.docx")
    .Execute();
```

Shows how to do mail merge operation for a single record from the stream using context.

```csharp
// There is a several ways to do mail merge operation using documents from the stream:
string[] fieldNames = new string[] { "FirstName", "Location", "SpecialCharsInName()" };
string[] fieldValues = new string[] { "James Bond", "London", "Classified" };

using (FileStream streamIn = new FileStream(MyDir + "Mail merge.doc", FileMode.Open, FileAccess.Read))
{
    MailMergerContext mailMergerContext = new MailMergerContext();
    mailMergerContext.SetSimpleDataSource(fieldNames, fieldValues);
    mailMergerContext.MailMergeOptions.TrimWhitespaces = true;

    using (FileStream streamOut = new FileStream(ArtifactsDir + "LowCode.MailMergeContextStream.docx", FileMode.Create, FileAccess.ReadWrite))
        MailMerger.Create(mailMergerContext)
            .From(streamIn)
            .To(streamOut, SaveFormat.Docx)
            .Execute();
}
```

### See Also {#see-also}

* class [MailMergeOptions](../../mailmergeoptions/)
* class [MailMergerContext](../)
* namespace [Aspose.Words.LowCode](../../../aspose.words.lowcode/)
* assembly [Aspose.Words](../../../)
