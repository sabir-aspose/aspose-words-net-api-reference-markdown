---
title: "CommentChar"
second_title: "Aspose.Words for .NET"
description: "Discover how to customize the CommentChar property in CsvDataLoadOptions to enhance your CSV data handling. Optimize your data loading today!"
type: docs
url: "/net/aspose.words.reporting/csvdataloadoptions/commentchar/"
source_url: "https://reference.aspose.com/words/net/aspose.words.reporting/csvdataloadoptions/commentchar/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:48:54+00:00"
---
## CsvDataLoadOptions.CommentChar property {#csvdataloadoptionscommentchar-property}

Gets or sets the character that is used to comment lines of CSV data.

```csharp
public char CommentChar { get; set; }
```

## Remarks {#remarks}

The default value is ‘#’ (number sign).

## Examples {#examples}

Shows how to use CSV as a data source (string).

```csharp
Document doc = new Document(MyDir + "Reporting engine template - CSV data destination.docx");

CsvDataLoadOptions loadOptions = new CsvDataLoadOptions(true);
loadOptions.Delimiter = ';';
loadOptions.CommentChar = '$';
loadOptions.HasHeaders = true;
loadOptions.QuoteChar = '"';

CsvDataSource dataSource = new CsvDataSource(MyDir + "List of people.csv", loadOptions);
BuildReport(doc, dataSource, "persons");

doc.Save(ArtifactsDir + "ReportingEngine.CsvDataString.docx");
```

### See Also {#see-also}

* class [CsvDataLoadOptions](../)
* namespace [Aspose.Words.Reporting](../../../aspose.words.reporting/)
* assembly [Aspose.Words](../../../)
