---
title: "AlwaysGenerateRootObject"
second_title: "Aspose.Words for .NET"
description: "Discover how the JsonDataLoadOptions AlwaysGenerateRootObject property enhances your JSON data handling by ensuring a consistent root object for seamless integration."
type: docs
url: "/net/aspose.words.reporting/jsondataloadoptions/alwaysgeneraterootobject/"
source_url: "https://reference.aspose.com/words/net/aspose.words.reporting/jsondataloadoptions/alwaysgeneraterootobject/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:49:00+00:00"
---
## JsonDataLoadOptions.AlwaysGenerateRootObject property {#jsondataloadoptionsalwaysgeneraterootobject-property}

Gets or sets a flag indicating whether a generated data source will always contain an object for a JSON root element. If a JSON root element contains a single complex property, such an object is not created by default.

```csharp
public bool AlwaysGenerateRootObject { get; set; }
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
