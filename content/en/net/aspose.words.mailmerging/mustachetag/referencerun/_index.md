---
title: "ReferenceRun"
second_title: "Aspose.Words for .NET"
description: "Discover MustacheTag ReferenceRun. Access the run that marks the start of your tag for seamless data management and enhanced performance."
type: docs
url: "/net/aspose.words.mailmerging/mustachetag/referencerun/"
source_url: "https://reference.aspose.com/words/net/aspose.words.mailmerging/mustachetag/referencerun/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:44:01+00:00"
---
## MustacheTag.ReferenceRun property {#mustachetagreferencerun-property}

Gets the run that contains the beginning of the tag.

```csharp
public Run ReferenceRun { get; }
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

* class [Run](../../../aspose.words/run/)
* class [MustacheTag](../)
* namespace [Aspose.Words.MailMerging](../../../aspose.words.mailmerging/)
* assembly [Aspose.Words](../../../)
