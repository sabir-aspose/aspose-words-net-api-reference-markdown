---
title: "ImageStream"
second_title: "Aspose.Words for .NET"
description: "Discover how the ImageFieldMergingArgs ImageStream property enhances your mail merge by seamlessly integrating images for professional results."
type: docs
url: "/net/aspose.words.mailmerging/imagefieldmergingargs/imagestream/"
source_url: "https://reference.aspose.com/words/net/aspose.words.mailmerging/imagefieldmergingargs/imagestream/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:43:09+00:00"
---
## ImageFieldMergingArgs.ImageStream property {#imagefieldmergingargsimagestream-property}

Specifies the stream for the mail merge engine to read an image from.

```csharp
public Stream ImageStream { get; set; }
```

## Remarks {#remarks}

Aspose.Words closes this stream after it merges the image into the document.

## Examples {#examples}

Shows how to insert images stored in a database BLOB field into a report.

```csharp
Document doc = new Document(MyDir + "Mail merge destination - Northwind employees.docx");

doc.MailMerge.FieldMergingCallback = new HandleMergeImageFieldFromBlob();

string connString = $"Data Source={DatabaseDir + "Northwind.db"}";
string query = "SELECT FirstName, LastName, Title, Address, City, Region, Country, PhotoBLOB FROM Employees";

using (SqliteConnection conn = new SqliteConnection(connString))
{
    conn.Open();

    // Open the data reader, which needs to be in a mode that reads all records at once.
    SqliteCommand cmd = new SqliteCommand(query, conn);
    IDataReader dataReader = cmd.ExecuteReader();

    doc.MailMerge.ExecuteWithRegions(dataReader, "Employees");
}

doc.Save(ArtifactsDir + "MailMergeEvent.ImageFromBlob.docx");
```

Shows how to insert images stored in a database BLOB field into a report (HandleMergeImageFieldFromBlob).

```csharp
private class HandleMergeImageFieldFromBlob : IFieldMergingCallback
{
    void IFieldMergingCallback.FieldMerging(FieldMergingArgs args)
    {
        // Do nothing.
    }

    /// <summary>
    /// This is called when a mail merge encounters a MERGEFIELD in the document with an "Image:" tag in its name.
    /// </summary>
    void IFieldMergingCallback.ImageFieldMerging(ImageFieldMergingArgs e)
    {
        MemoryStream imageStream = new MemoryStream((byte[])e.FieldValue);
        e.ImageStream = imageStream;
    }
}
```

### See Also {#see-also}

* class [ImageFieldMergingArgs](../)
* namespace [Aspose.Words.MailMerging](../../../aspose.words.mailmerging/)
* assembly [Aspose.Words](../../../)
