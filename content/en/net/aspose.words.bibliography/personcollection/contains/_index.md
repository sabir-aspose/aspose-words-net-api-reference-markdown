---
title: "Contains"
second_title: "Aspose.Words for .NET"
description: "Discover if a PersonCollection includes a specific individual with our efficient Contains method. Simplify your data management today!"
type: docs
url: "/net/aspose.words.bibliography/personcollection/contains/"
source_url: "https://reference.aspose.com/words/net/aspose.words.bibliography/personcollection/contains/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:13:53+00:00"
---
## PersonCollection.Contains method {#personcollectioncontains-method}

Determines whether the collection contains a specific person.

```csharp
public bool Contains(Person person)
```

| Parameter | Type | Description |
| --- | --- | --- |
| person | Person | The person to locate in the collection. |

## Examples {#examples}

Shows how to work with person collection.

```csharp
// Create a new person collection.
PersonCollection persons = new PersonCollection();
Person person = new Person("Roxanne", "Brielle", "Tejeda_updated");
// Add new person to the collection.
persons.Add(person);
Assert.That(persons.Count, Is.EqualTo(1));
// Remove person from the collection if it exists.
if (persons.Contains(person))
    persons.Remove(person);
Assert.That(persons.Count, Is.EqualTo(0));

// Create person collection with two persons.
persons = new PersonCollection(new Person[] { new Person("Roxanne_1", "Brielle_1", "Tejeda_1"), new Person("Roxanne_2", "Brielle_2", "Tejeda_2") });
Assert.That(persons.Count, Is.EqualTo(2));
// Remove person from the collection by the index.
persons.RemoveAt(0);
Assert.That(persons.Count, Is.EqualTo(1));
// Remove all persons from the collection.
persons.Clear();
Assert.That(persons.Count, Is.EqualTo(0));
```

### See Also {#see-also}

* class [Person](../../person/)
* class [PersonCollection](../)
* namespace [Aspose.Words.Bibliography](../../../aspose.words.bibliography/)
* assembly [Aspose.Words](../../../)
