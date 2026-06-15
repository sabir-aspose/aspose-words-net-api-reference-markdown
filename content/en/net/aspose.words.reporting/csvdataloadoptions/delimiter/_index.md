---
title: "Delimiter"
second_title: "Aspose.Words for .NET"
description: "Discover the CsvDataLoadOptions Delimiter property to easily customize column delimiters for efficient data loading. Optimize your data management today!"
type: docs
url: "/net/aspose.words.reporting/csvdataloadoptions/delimiter/"
source_url: "https://reference.aspose.com/words/net/aspose.words.reporting/csvdataloadoptions/delimiter/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:48:56+00:00"
---
## CsvDataLoadOptions.Delimiter property {#csvdataloadoptionsdelimiter-property}

Gets or sets the character to be used as a column delimiter.

```csharp
public char Delimiter { get; set; }
```

## Remarks {#remarks}

The default value is ‘,’ (comma).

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
