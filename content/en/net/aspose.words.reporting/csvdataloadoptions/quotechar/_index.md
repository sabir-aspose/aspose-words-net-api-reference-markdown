---
title: "QuoteChar"
second_title: "Aspose.Words for .NET"
description: "Discover the CsvDataLoadOptions QuoteChar property to easily customize field value quoting for seamless data handling and improved CSV management."
type: docs
url: "/net/aspose.words.reporting/csvdataloadoptions/quotechar/"
source_url: "https://reference.aspose.com/words/net/aspose.words.reporting/csvdataloadoptions/quotechar/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:48:57+00:00"
---
## CsvDataLoadOptions.QuoteChar property {#csvdataloadoptionsquotechar-property}

Gets or sets the character that is used to quote field values.

```csharp
public char QuoteChar { get; set; }
```

## Remarks {#remarks}

The default value is ‘"’ (quotation mark).

Double the character to place it into quoted text.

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
