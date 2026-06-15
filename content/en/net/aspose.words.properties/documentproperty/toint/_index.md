---
title: "ToInt"
second_title: "Aspose.Words for .NET"
description: "Convert DocumentProperty values to integers effortlessly with the ToInt method. Unlock seamless data handling for your applications!"
type: docs
url: "/net/aspose.words.properties/documentproperty/toint/"
source_url: "https://reference.aspose.com/words/net/aspose.words.properties/documentproperty/toint/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:47:44+00:00"
---
## DocumentProperty.ToInt method {#documentpropertytoint-method}

Returns the property value as integer.

```csharp
public int ToInt()
```

## Remarks {#remarks}

Throws an exception if the property type is not Number.

## Examples {#examples}

Shows various type conversion methods of custom document properties.

```csharp
Document doc = new Document();
CustomDocumentProperties properties = doc.CustomDocumentProperties;

DateTime authDate = DateTime.Today;
properties.Add("Authorized", true);
properties.Add("Authorized By", "John Doe");
properties.Add("Authorized Date", authDate);
properties.Add("Authorized Revision", doc.BuiltInDocumentProperties.RevisionNumber);
properties.Add("Authorized Amount", 123.45);

Assert.That(properties["Authorized"].ToBool(), Is.EqualTo(true));
Assert.That(properties["Authorized By"].ToString(), Is.EqualTo("John Doe"));
Assert.That(properties["Authorized Date"].ToDateTime(), Is.EqualTo(authDate));
Assert.That(properties["Authorized Revision"].ToInt(), Is.EqualTo(1));
Assert.That(properties["Authorized Amount"].ToDouble(), Is.EqualTo(123.45d));
```

### See Also {#see-also}

* class [DocumentProperty](../)
* namespace [Aspose.Words.Properties](../../../aspose.words.properties/)
* assembly [Aspose.Words](../../../)
