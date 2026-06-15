---
title: "StartMustacheTag"
second_title: "Aspose.Words for .NET"
description: "Discover the MailMergeRegionInfo StartMustacheTag property, which provides an essential start tag for seamless document regions in your projects."
type: docs
url: "/net/aspose.words.mailmerging/mailmergeregioninfo/startmustachetag/"
source_url: "https://reference.aspose.com/words/net/aspose.words.mailmerging/mailmergeregioninfo/startmustachetag/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:43:51+00:00"
---
## MailMergeRegionInfo.StartMustacheTag property {#mailmergeregioninfostartmustachetag-property}

Returns a start “mustache” tag for the region.

```csharp
public MustacheTag StartMustacheTag { get; }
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
