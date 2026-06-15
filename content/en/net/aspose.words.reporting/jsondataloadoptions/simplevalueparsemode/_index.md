---
title: "SimpleValueParseMode"
second_title: "Aspose.Words for .NET"
description: "Discover how the SimpleValueParseMode property in JsonDataLoadOptions enhances JSON parsing for nulls, booleans, numbers, and strings. Optimize your data loading today!"
type: docs
url: "/net/aspose.words.reporting/jsondataloadoptions/simplevalueparsemode/"
source_url: "https://reference.aspose.com/words/net/aspose.words.reporting/jsondataloadoptions/simplevalueparsemode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:49:04+00:00"
---
## JsonDataLoadOptions.SimpleValueParseMode property {#jsondataloadoptionssimplevalueparsemode-property}

Gets or sets a mode for parsing JSON simple values (null, boolean, number, integer, and string) while loading JSON. Such a mode does not affect parsing of date-time values. The default is Loose.

```csharp
public JsonSimpleValueParseMode SimpleValueParseMode { get; set; }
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

* enum [JsonSimpleValueParseMode](../../jsonsimplevalueparsemode/)
* class [JsonDataLoadOptions](../)
* namespace [Aspose.Words.Reporting](../../../aspose.words.reporting/)
* assembly [Aspose.Words](../../../)
