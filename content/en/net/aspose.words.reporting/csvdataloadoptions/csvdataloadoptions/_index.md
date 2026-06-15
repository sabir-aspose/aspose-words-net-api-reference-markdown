---
title: "CsvDataLoadOptions"
second_title: "Aspose.Words for .NET"
description: "Discover the CsvDataLoadOptions constructor\u2014easily initialize with default settings for efficient data loading and seamless integration."
type: docs
url: "/net/aspose.words.reporting/csvdataloadoptions/csvdataloadoptions/"
source_url: "https://reference.aspose.com/words/net/aspose.words.reporting/csvdataloadoptions/csvdataloadoptions/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:48:55+00:00"
---
## CsvDataLoadOptions() {#constructor}

Initializes a new instance of this class with default options.

```csharp
public CsvDataLoadOptions()
```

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

---

## CsvDataLoadOptions(*bool*) {#constructor_1}

Initializes a new instance of this class with specifying whether CSV data contains column names at the first line.

```csharp
public CsvDataLoadOptions(bool hasHeaders)
```

## Examples {#examples-1}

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

### See Also {#see-also-1}

* class [CsvDataLoadOptions](../)
* namespace [Aspose.Words.Reporting](../../../aspose.words.reporting/)
* assembly [Aspose.Words](../../../)
