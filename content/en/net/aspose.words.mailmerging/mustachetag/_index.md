---
title: "MustacheTag"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.MailMerging.MustacheTag class\u2014efficiently handle mustache tags for seamless document automation and enhanced mail merging."
type: docs
url: "/net/aspose.words.mailmerging/mustachetag/"
source_url: "https://reference.aspose.com/words/net/aspose.words.mailmerging/mustachetag/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:44:00+00:00"
---
## MustacheTag class {#mustachetag-class}

Represents “mustache” tag.

```csharp
public class MustacheTag
```

## Properties {#properties}

| Name | Description |
| --- | --- |
| [ReferenceOffset](../../aspose.words.mailmerging/mustachetag/referenceoffset/) { get; } | Gets the zero-based starting position of the tag from the start of the [`ReferenceRun`](./referencerun/). |
| [ReferenceRun](../../aspose.words.mailmerging/mustachetag/referencerun/) { get; } | Gets the run that contains the beginning of the tag. |
| [Text](../../aspose.words.mailmerging/mustachetag/text/) { get; } | Gets the text of the tag. |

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

* namespace [Aspose.Words.MailMerging](../../aspose.words.mailmerging/)
* assembly [Aspose.Words](../../)
