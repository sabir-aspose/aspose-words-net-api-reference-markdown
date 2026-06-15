---
title: "EndMustacheTag"
second_title: "Aspose.Words for .NET"
description: "Discover the MailMergeRegionInfo EndMustacheTag property, which efficiently returns the end mustache tag for your document regions. Optimize your workflow!"
type: docs
url: "/net/aspose.words.mailmerging/mailmergeregioninfo/endmustachetag/"
source_url: "https://reference.aspose.com/words/net/aspose.words.mailmerging/mailmergeregioninfo/endmustachetag/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:43:44+00:00"
---
## MailMergeRegionInfo.EndMustacheTag property {#mailmergeregioninfoendmustachetag-property}

Returns an end “mustache” tag for the region.

```csharp
public MustacheTag EndMustacheTag { get; }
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

* class [MustacheTag](../../mustachetag/)
* class [MailMergeRegionInfo](../)
* namespace [Aspose.Words.MailMerging](../../../aspose.words.mailmerging/)
* assembly [Aspose.Words](../../../)
