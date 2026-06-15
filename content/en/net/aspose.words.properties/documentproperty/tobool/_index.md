---
title: "ToBool"
second_title: "Aspose.Words for .NET"
description: "Discover the DocumentProperty ToBool method that efficiently converts property values to boolean for seamless data handling and enhanced coding efficiency."
type: docs
url: "/net/aspose.words.properties/documentproperty/tobool/"
source_url: "https://reference.aspose.com/words/net/aspose.words.properties/documentproperty/tobool/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:47:41+00:00"
---
## DocumentProperty.ToBool method {#documentpropertytobool-method}

Returns the property value as bool.

```csharp
public bool ToBool()
```

## Remarks {#remarks}

Throws an exception if the property type is not Boolean.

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
