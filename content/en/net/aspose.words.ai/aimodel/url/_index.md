---
title: "Url"
second_title: "Aspose.Words for .NET"
description: "Specifies the AI model endpoint URL in Aspose.Words for accurate connection setup."
type: docs
url: "/net/aspose.words.ai/aimodel/url/"
source_url: "https://reference.aspose.com/words/net/aspose.words.ai/aimodel/url/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:12:55+00:00"
---
## AiModel.Url property {#aimodelurl-property}

Gets or sets a URL of the model. The default value is specific for the model.

```csharp
public abstract string Url { get; set; }
```

## Examples {#examples}

Shows how to use self-hosted AI model based on OpenAiModel.

```csharp
public void SelfHostedModel()
{
    Document doc = new Document(MyDir + "Big document.docx");

    string apiKey = Environment.GetEnvironmentVariable("API_KEY");
    // Use OpenAI generative language models.
    AiModel model = new CustomAiModel("my-model-24b", "https://my.a.com/").WithApiKey(apiKey);

    Document translatedDoc = model.Translate(doc, Language.Russian);
    translatedDoc.Save(ArtifactsDir + "AI.SelfHostedModel.docx");
}

/// <summary>
/// Custom self-hosted AI model.
/// </summary>
internal class CustomAiModel : OpenAiModel
{
    internal CustomAiModel(string name, string url) : base(name)
    {
        mUrl = url;
    }

    public override string Url
    {
        get { return mUrl; }
    }

    private readonly string mUrl;
}
```

Shows how to change model default url.

```csharp
string apiKey = Environment.GetEnvironmentVariable("API_KEY");
AiModel model = AiModel.Create(AiModelType.Gpt4OMini).WithApiKey(apiKey);
// Default value "https://api.openai.com/".
model.Url = "https://my.a.com/";
```

### See Also {#see-also}

* class [AiModel](../)
* namespace [Aspose.Words.AI](../../../aspose.words.ai/)
* assembly [Aspose.Words](../../../)
