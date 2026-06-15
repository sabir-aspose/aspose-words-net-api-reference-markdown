---
title: "ImageFieldMerging"
second_title: "Aspose.Words for .NET"
description: "Discover the ImageFieldMerging method in IFieldMergingCallback, designed for seamless image insertion in Aspose.Words mail merge. Enhance your document automation!"
type: docs
url: "/net/aspose.words.mailmerging/ifieldmergingcallback/imagefieldmerging/"
source_url: "https://reference.aspose.com/words/net/aspose.words.mailmerging/ifieldmergingcallback/imagefieldmerging/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:43:05+00:00"
---
## IFieldMergingCallback.ImageFieldMerging method {#ifieldmergingcallbackimagefieldmerging-method}

Called when the Aspose.Words mail merge engine is about to insert an image into a merge field.

```csharp
public void ImageFieldMerging(ImageFieldMergingArgs args)
```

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

* class [ImageFieldMergingArgs](../../imagefieldmergingargs/)
* interface [IFieldMergingCallback](../)
* namespace [Aspose.Words.MailMerging](../../../aspose.words.mailmerging/)
* assembly [Aspose.Words](../../../)
