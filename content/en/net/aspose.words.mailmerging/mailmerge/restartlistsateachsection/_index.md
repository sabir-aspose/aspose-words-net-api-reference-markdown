---
title: "RestartListsAtEachSection"
second_title: "Aspose.Words for .NET"
description: "Discover the MailMerge RestartListsAtEachSection property\u2014control list resets in each section for seamless mail merges. Enhance your document precision today!"
type: docs
url: "/net/aspose.words.mailmerging/mailmerge/restartlistsateachsection/"
source_url: "https://reference.aspose.com/words/net/aspose.words.mailmerging/mailmerge/restartlistsateachsection/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:43:36+00:00"
---
## MailMerge.RestartListsAtEachSection property {#mailmergerestartlistsateachsection-property}

Gets or sets a value indicating whether lists are restarted at each section after executing of a mail merge.

```csharp
public bool RestartListsAtEachSection { get; set; }
```

## Remarks {#remarks}

The default value is `true`.

## Examples {#examples}

Shows how to control whether or not list numbering is restarted at each section when mail merge is performed.

```csharp
Document doc = new Document(MyDir + "Section breaks with numbering.docx");

doc.MailMerge.RestartListsAtEachSection = false;
doc.MailMerge.Execute(new string[0], new object[0]);

doc.Save(ArtifactsDir + "MailMerge.RestartListsAtEachSection.pdf");
```

### See Also {#see-also}

* class [MailMerge](../)
* namespace [Aspose.Words.MailMerging](../../../aspose.words.mailmerging/)
* assembly [Aspose.Words](../../../)
