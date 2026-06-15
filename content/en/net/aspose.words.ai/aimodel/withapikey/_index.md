---
title: "WithApiKey"
second_title: "Aspose.Words for .NET"
description: "Unlock the power of AiModel with the WithApiKey method. Effortlessly set your API key for enhanced functionality and seamless integration."
type: docs
url: "/net/aspose.words.ai/aimodel/withapikey/"
source_url: "https://reference.aspose.com/words/net/aspose.words.ai/aimodel/withapikey/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:12:55+00:00"
---
## AiModel.WithApiKey method {#aimodelwithapikey-method}

Sets a specified API key to the model.

```csharp
public AiModel WithApiKey(string apiKey)
```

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

* class [AiModel](../)
* namespace [Aspose.Words.AI](../../../aspose.words.ai/)
* assembly [Aspose.Words](../../../)
