---
title: "WithProject"
second_title: "Aspose.Words for .NET"
description: "Enhance your AI capabilities with the OpenAiModel's WithProject method\u2014easily assign projects to optimize performance and streamline your workflow."
type: docs
url: "/net/aspose.words.ai/openaimodel/withproject/"
source_url: "https://reference.aspose.com/words/net/aspose.words.ai/openaimodel/withproject/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:13:12+00:00"
---
## OpenAiModel.WithProject method {#openaimodelwithproject-method}

Sets a specified Project to the model.

```csharp
public OpenAiModel WithProject(string projectId)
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

* class [OpenAiModel](../)
* namespace [Aspose.Words.AI](../../../aspose.words.ai/)
* assembly [Aspose.Words](../../../)
