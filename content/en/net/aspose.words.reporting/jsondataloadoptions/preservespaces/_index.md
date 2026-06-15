---
title: "PreserveSpaces"
second_title: "Aspose.Words for .NET"
description: "Discover how the JsonDataLoadOptions PreserveSpaces property enhances JSON data handling by preserving leading and trailing spaces for accurate string values."
type: docs
url: "/net/aspose.words.reporting/jsondataloadoptions/preservespaces/"
source_url: "https://reference.aspose.com/words/net/aspose.words.reporting/jsondataloadoptions/preservespaces/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:49:03+00:00"
---
## JsonDataLoadOptions.PreserveSpaces property {#jsondataloadoptionspreservespaces-property}

Gets or sets a flag indicating whether leading and trailing spaces should be preserved when loading string values of JSON data.

```csharp
public bool PreserveSpaces { get; set; }
```

## Remarks {#remarks}

The default value is `false`.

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
