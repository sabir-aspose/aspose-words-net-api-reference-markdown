---
title: "UniqueTag"
second_title: "Aspose.Words for .NET"
description: "Discover the OdsoRecipientData UniqueTag property, defining unique record contents. Optimize your data management with this essential feature."
type: docs
url: "/net/aspose.words.settings/odsorecipientdata/uniquetag/"
source_url: "https://reference.aspose.com/words/net/aspose.words.settings/odsorecipientdata/uniquetag/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:57:26+00:00"
---
## OdsoRecipientData.UniqueTag property {#odsorecipientdatauniquetag-property}

Specifies the contents of a given record in the column containing unique data. The default value is `null`.

```csharp
public byte[] UniqueTag { get; set; }
```

## Examples {#examples}

Shows how to access the collection of data that designates which merge data source records a mail merge will exclude.

```csharp
Document doc = new Document(MyDir + "Odso data.docx");

OdsoRecipientDataCollection dataCollection = doc.MailMergeSettings.Odso.RecipientDatas;

Assert.That(dataCollection.Count, Is.EqualTo(70));

using (IEnumerator<OdsoRecipientData> enumerator = dataCollection.GetEnumerator())
{
    int index = 0;
    while (enumerator.MoveNext())
    {
        Console.WriteLine(
            $"Odso recipient data index {index++} will {(enumerator.Current.Active ? "" : "not ")}be imported upon mail merge.");
        Console.WriteLine($"\tColumn #{enumerator.Current.Column}");
        Console.WriteLine($"\tHash code: {enumerator.Current.Hash}");
        Console.WriteLine($"\tContents array length: {enumerator.Current.UniqueTag.Length}");
    }
}

// We can clone the elements in this collection.
Assert.That(dataCollection[0].Clone(), Is.Not.EqualTo(dataCollection[0]));

// We can also remove elements individually, or clear the entire collection at once.
dataCollection.RemoveAt(0);

Assert.That(dataCollection.Count, Is.EqualTo(69));

dataCollection.Clear();

Assert.That(dataCollection.Count, Is.EqualTo(0));
```

### See Also {#see-also}

* class [OdsoRecipientData](../)
* namespace [Aspose.Words.Settings](../../../aspose.words.settings/)
* assembly [Aspose.Words](../../../)
