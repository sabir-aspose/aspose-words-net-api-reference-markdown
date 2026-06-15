---
title: "Add"
second_title: "Aspose.Words for .NET"
description: "Effortlessly enhance your data management with the OdsoRecipientDataCollection Add method\u2014quickly add objects to streamline your collection process."
type: docs
url: "/net/aspose.words.settings/odsorecipientdatacollection/add/"
source_url: "https://reference.aspose.com/words/net/aspose.words.settings/odsorecipientdatacollection/add/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:57:27+00:00"
---
## OdsoRecipientDataCollection.Add method {#odsorecipientdatacollectionadd-method}

Adds an object to the end of this collection.

```csharp
public int Add(OdsoRecipientData value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | OdsoRecipientData | The object to add. Cannot be `null`. |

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

* class [OdsoRecipientData](../../odsorecipientdata/)
* class [OdsoRecipientDataCollection](../)
* namespace [Aspose.Words.Settings](../../../aspose.words.settings/)
* assembly [Aspose.Words](../../../)
