---
title: "OdsoRecipientDataCollection"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words.Settings.OdsoRecipientDataCollection, a powerful typed collection for managing OdsoRecipientData efficiently in your applications."
type: docs
url: "/net/aspose.words.settings/odsorecipientdatacollection/"
source_url: "https://reference.aspose.com/words/net/aspose.words.settings/odsorecipientdatacollection/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:57:26+00:00"
---
## OdsoRecipientDataCollection class {#odsorecipientdatacollection-class}

A typed collection of [`OdsoRecipientData`](../odsorecipientdata/)

To learn more, visit the [Mail Merge and Reporting](https://docs.aspose.com/words/net/mail-merge-and-reporting/) documentation article.

```csharp
public class OdsoRecipientDataCollection : IEnumerable<OdsoRecipientData>
```

## Constructors {#constructors}

| Name | Description |
| --- | --- |
| [OdsoRecipientDataCollection](odsorecipientdatacollection/)() | The default constructor. |

## Properties {#properties}

| Name | Description |
| --- | --- |
| [Count](../../aspose.words.settings/odsorecipientdatacollection/count/) { get; } | Gets the number of elements contained in the collection. |
| [Item](../../aspose.words.settings/odsorecipientdatacollection/item/) { get; set; } | Gets or sets an item in this collection. |

## Methods {#methods}

| Name | Description |
| --- | --- |
| [Add](../../aspose.words.settings/odsorecipientdatacollection/add/)(*[OdsoRecipientData](../odsorecipientdata/)*) | Adds an object to the end of this collection. |
| [Clear](../../aspose.words.settings/odsorecipientdatacollection/clear/)() | Removes all elements from this collection. |
| [GetEnumerator](../../aspose.words.settings/odsorecipientdatacollection/getenumerator/)() | Returns an enumerator object that can be used to iterate over all items in the collection. |
| [RemoveAt](../../aspose.words.settings/odsorecipientdatacollection/removeat/)(*int*) | Removes the element at the specified index. |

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

* class [OdsoRecipientData](../odsorecipientdata/)
* namespace [Aspose.Words.Settings](../../aspose.words.settings/)
* assembly [Aspose.Words](../../)
