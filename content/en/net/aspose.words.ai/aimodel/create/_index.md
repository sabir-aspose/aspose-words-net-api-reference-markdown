---
title: "Create"
second_title: "Aspose.Words for .NET"
description: "Discover the AiModel Create method to effortlessly generate new AiModel class instances, enhancing your AI development with streamlined efficiency."
type: docs
url: "/net/aspose.words.ai/aimodel/create/"
source_url: "https://reference.aspose.com/words/net/aspose.words.ai/aimodel/create/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:12:52+00:00"
---
## AiModel.Create method {#aimodelcreate-method}

Creates a new instance of [`AiModel`](../) class.

```csharp
public static AiModel Create(AiModelType modelType)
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

* enum [AiModelType](../../aimodeltype/)
* class [AiModel](../)
* namespace [Aspose.Words.AI](../../../aspose.words.ai/)
* assembly [Aspose.Words](../../../)
