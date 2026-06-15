---
title: "Timeout"
second_title: "Aspose.Words for .NET"
description: "Sets how long Aspose.Words waits for AI responses, improving performance and reliability."
type: docs
url: "/net/aspose.words.ai/aimodel/timeout/"
source_url: "https://reference.aspose.com/words/net/aspose.words.ai/aimodel/timeout/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:12:53+00:00"
---
## AiModel.Timeout property {#aimodeltimeout-property}

Gets or sets the number of milliseconds to wait before the request to AI model times out. The default value is 100,000 milliseconds (100 seconds).

```csharp
public int Timeout { get; set; }
```

## Examples {#examples}

Shows how to change model default timeout.

```csharp
string apiKey = Environment.GetEnvironmentVariable("API_KEY");
AiModel model = AiModel.Create(AiModelType.Gpt4OMini).WithApiKey(apiKey);
// Default value 100000ms.
model.Timeout = 250000;
```

### See Also {#see-also}

* class [AiModel](../)
* namespace [Aspose.Words.AI](../../../aspose.words.ai/)
* assembly [Aspose.Words](../../../)
