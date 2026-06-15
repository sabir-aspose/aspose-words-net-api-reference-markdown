---
title: "SummaryLength"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.AI.SummaryLength enum, offering flexible summary length options for enhanced document summarization and improved content clarity."
type: docs
url: "/net/aspose.words.ai/summarylength/"
source_url: "https://reference.aspose.com/words/net/aspose.words.ai/summarylength/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:13:15+00:00"
---
## SummaryLength enumeration {#summarylength-enumeration}

Enumerates possible lengths of summary.

```csharp
public enum SummaryLength
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| VeryShort | `0` | Try to generate 1-2 sentences. |
| Short | `1` | Try to generate 3-4 sentences. |
| Medium | `2` | Try to generate 5-6 sentences. |
| Long | `3` | Try to generate 7-10 sentences. |
| VeryLong | `4` | Try to generate 11-20 sentences. |

## Examples {#examples}

Shows how to summarize text using OpenAI and Google models.

```csharp
Document firstDoc = new Document(MyDir + "Big document.docx");
Document secondDoc = new Document(MyDir + "Document.docx");

string apiKey = Environment.GetEnvironmentVariable("API_KEY");
// Use OpenAI or Google generative language models.
AiModel model = ((OpenAiModel)AiModel.Create(AiModelType.Gpt4OMini).WithApiKey(apiKey)).WithOrganization("Organization").WithProject("Project");

SummarizeOptions options = new SummarizeOptions();

options.SummaryLength = SummaryLength.Short;
Document oneDocumentSummary = model.Summarize(firstDoc, options);
oneDocumentSummary.Save(ArtifactsDir + "AI.AiSummarize.One.docx");

options.SummaryLength = SummaryLength.Long;
Document multiDocumentSummary = model.Summarize(new Document[] { firstDoc, secondDoc }, options);
multiDocumentSummary.Save(ArtifactsDir + "AI.AiSummarize.Multi.docx");
```

### See Also {#see-also}

* namespace [Aspose.Words.AI](../../aspose.words.ai/)
* assembly [Aspose.Words](../../)
