---
title: "MailMergeDataType"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.MailMergeDataType enum for seamless integration of external data sources in your document automation projects."
type: docs
url: "/net/aspose.words.settings/mailmergedatatype/"
source_url: "https://reference.aspose.com/words/net/aspose.words.settings/mailmergedatatype/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:56:42+00:00"
---
## MailMergeDataType enumeration {#mailmergedatatype-enumeration}

Specifies the type of an external mail merge data source.

```csharp
public enum MailMergeDataType
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| None | `-1` | No mail merge data source is specified. |
| TextFile | `0` | Specifies that a given document has been connected to a text file via the Dynamic Data Exchange (DDE) system. |
| Database | `1` | Specifies that a given document has been connected to an Access database via the Dynamic Data Exchange (DDE) system. |
| Spreadsheet | `2` | Specifies that a given document has been connected to an Excel spreadsheet via the Dynamic Data Exchange (DDE) system. |
| Query | `3` | Specifies that a given document has been connected to an external data source using an external query tool. |
| Odbc | `4` | Specifies that a given document has been connected to an external data source via the Open Database Connectivity interface. |
| Native | `5` | Specifies that a given document has been connected to an external data source via the Office Data Source Object (ODSO) interface. |
| Default | `-1` | Equals to None. |

## Examples {#examples}

Shows how to execute a mail merge with data from an Office Data Source Object.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Write("Dear ");
builder.InsertField("MERGEFIELD FirstName", "<FirstName>");
builder.Write(" ");
builder.InsertField("MERGEFIELD LastName", "<LastName>");
builder.Writeln(": ");
builder.InsertField("MERGEFIELD Message", "<Message>");

// Create a data source in the form of an ASCII file, with the "|" character
// acting as the delimiter that separates columns. The first line contains the three columns' names,
// and each subsequent line is a row with their respective values.
string[] lines = { "FirstName|LastName|Message",
    "John|Doe|Hello! This message was created with Aspose Words mail merge." };
string dataSrcFilename = ArtifactsDir + "MailMerge.MailMergeSettings.DataSource.txt";

File.WriteAllLines(dataSrcFilename, lines);

MailMergeSettings settings = doc.MailMergeSettings;
settings.MainDocumentType = MailMergeMainDocumentType.MailingLabels;
settings.CheckErrors = MailMergeCheckErrors.Simulate;
settings.DataType = MailMergeDataType.Native;
settings.DataSource = dataSrcFilename;
settings.Query = "SELECT * FROM " + doc.MailMergeSettings.DataSource;
settings.LinkToQuery = true;
settings.ViewMergedData = true;

Assert.That(settings.Destination, Is.EqualTo(MailMergeDestination.Default));
Assert.That(settings.DoNotSupressBlankLines, Is.False);

Odso odso = settings.Odso;
odso.DataSource = dataSrcFilename;
odso.DataSourceType = OdsoDataSourceType.Text;
odso.ColumnDelimiter = '|';
odso.FirstRowContainsColumnNames = true;

Assert.That(odso.Clone(), Is.Not.SameAs(odso));
Assert.That(settings.Clone(), Is.Not.SameAs(settings));

// Opening this document in Microsoft Word will execute the mail merge before displaying the contents. 
doc.Save(ArtifactsDir + "MailMerge.MailMergeSettings.docx");
```

### See Also {#see-also}

* property [DataType](../mailmergesettings/datatype/)
* namespace [Aspose.Words.Settings](../../aspose.words.settings/)
* assembly [Aspose.Words](../../)
