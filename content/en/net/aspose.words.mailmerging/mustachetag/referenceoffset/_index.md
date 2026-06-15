---
title: "ReferenceOffset"
second_title: "Aspose.Words for .NET"
description: "Discover the MustacheTag ReferenceOffset property, which reveals the zero-based starting position of tags in your ReferenceRun for precise data management."
type: docs
url: "/net/aspose.words.mailmerging/mustachetag/referenceoffset/"
source_url: "https://reference.aspose.com/words/net/aspose.words.mailmerging/mustachetag/referenceoffset/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:44:00+00:00"
---
## MustacheTag.ReferenceOffset property {#mustachetagreferenceoffset-property}

Gets the zero-based starting position of the tag from the start of the [`ReferenceRun`](../referencerun/).

```csharp
public int ReferenceOffset { get; }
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
