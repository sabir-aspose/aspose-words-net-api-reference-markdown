---
title: "JsonDataLoadOptions"
second_title: "Aspose.Words for .NET"
description: "Discover the JsonDataLoadOptions constructor, effortlessly initialize your data loading with customizable default settings for optimal performance."
type: docs
url: "/net/aspose.words.reporting/jsondataloadoptions/jsondataloadoptions/"
source_url: "https://reference.aspose.com/words/net/aspose.words.reporting/jsondataloadoptions/jsondataloadoptions/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:49:01+00:00"
---
## JsonDataLoadOptions constructor {#jsondataloadoptions-constructor}

Initializes a new instance of this class with default options.

```csharp
public JsonDataLoadOptions()
```

## Examples {#examples}

Shows how to use JSON as a data source (string).

```csharp
Document doc = new Document(MyDir + "Reporting engine template - JSON data destination.docx");

JsonDataLoadOptions options = new JsonDataLoadOptions
{
    ExactDateTimeParseFormats = new List<string> {"MM/dd/yyyy", "MM.d.yy", "MM d yy"},
    AlwaysGenerateRootObject = true,
    PreserveSpaces = true,
    SimpleValueParseMode = JsonSimpleValueParseMode.Loose
};

JsonDataSource dataSource = new JsonDataSource(MyDir + "List of people.json", options);
BuildReport(doc, dataSource, "persons");

doc.Save(ArtifactsDir + "ReportingEngine.JsonDataString.docx");
```

### See Also {#see-also}

* class [JsonDataLoadOptions](../)
* namespace [Aspose.Words.Reporting](../../../aspose.words.reporting/)
* assembly [Aspose.Words](../../../)
