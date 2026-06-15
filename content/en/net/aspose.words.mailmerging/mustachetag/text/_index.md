---
title: "Text"
second_title: "Aspose.Words for .NET"
description: "Discover the MustacheTag Text property to effortlessly retrieve and utilize tag text for enhanced data handling and seamless integration."
type: docs
url: "/net/aspose.words.mailmerging/mustachetag/text/"
source_url: "https://reference.aspose.com/words/net/aspose.words.mailmerging/mustachetag/text/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:44:02+00:00"
---
## MustacheTag.Text property {#mustachetagtext-property}

Gets the text of the tag.

```csharp
public string Text { get; }
```

## Examples {#examples}

Shows how to work with the mustache tags.

```csharp
Document document = new Document(MyDir + "Mail merge mustache tags.docx");
document.MailMerge.UseNonMergeFields = true;

MailMergeRegionInfo hierarchy = document.MailMerge.GetRegionsHierarchy();

foreach (MustacheTag mustacheTag in hierarchy.MustacheTags)
{
    Console.WriteLine(mustacheTag.Text);
    Console.WriteLine(mustacheTag.ReferenceOffset);
    Console.WriteLine(mustacheTag.ReferenceRun);
}

foreach (MailMergeRegionInfo region in hierarchy.Regions)
{
    Console.WriteLine(region.StartMustacheTag.Text);
    Console.WriteLine(region.EndMustacheTag.Text);
}
```

### See Also {#see-also}

* class [MustacheTag](../)
* namespace [Aspose.Words.MailMerging](../../../aspose.words.mailmerging/)
* assembly [Aspose.Words](../../../)
