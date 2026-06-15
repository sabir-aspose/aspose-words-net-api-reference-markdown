---
title: "GetEffectiveValue"
second_title: "Aspose.Words for .NET"
description: "Discover the ListLevel GetEffectiveValue method to easily retrieve string representations of list items. Customize with NumberStyle and format options!"
type: docs
url: "/net/aspose.words.lists/listlevel/geteffectivevalue/"
source_url: "https://reference.aspose.com/words/net/aspose.words.lists/listlevel/geteffectivevalue/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:40:21+00:00"
---
## ListLevel.GetEffectiveValue method {#listlevelgeteffectivevalue-method}

Reports the string representation of the [`ListLevel`](../) object for the specified index of the list item. Parameters specify the [`NumberStyle`](../../../aspose.words/numberstyle/) and an optional format string used when Custom is specified.

```csharp
public static string GetEffectiveValue(int index, NumberStyle numberStyle, 
    string customNumberStyleFormat)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | Int32 | The index of the list item (must be in the range from 1 to 32767). |
| numberStyle | NumberStyle | The [`NumberStyle`](../../../aspose.words/numberstyle/) of the [`ListLevel`](../) object. |
| customNumberStyleFormat | String | The optional format string used when Custom is specified (e.g. “a, ç, ĝ, …”). In other cases, this parameter must be `null` or empty. |

### Return Value {#return-value}

The string representation of the [`ListLevel`](../) object, described by the *numberStyle* parameter and the *customNumberStyleFormat* parameter, in the list item at the position determined by the *index* parameter.

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentException | *customNumberStyleFormat* is `null` or empty when the *numberStyle* is custom.-or- *customNumberStyleFormat* is not `null` or empty when the *numberStyle* is non-custom.-or- *customNumberStyleFormat* is invalid. |
| ArgumentOutOfRangeException | index is out of range. |

## Examples {#examples}

Shows how to get the format for a list with the custom number style.

```csharp
Document doc = new Document(MyDir + "List with leading zero.docx");

ListLevel listLevel = doc.FirstSection.Body.Paragraphs[0].ListFormat.ListLevel;

string customNumberStyleFormat = string.Empty;

if (listLevel.NumberStyle == NumberStyle.Custom)
    customNumberStyleFormat = listLevel.CustomNumberStyleFormat;

Assert.That(customNumberStyleFormat, Is.EqualTo("001, 002, 003, ..."));

// We can get value for the specified index of the list item.
Assert.That(ListLevel.GetEffectiveValue(4, NumberStyle.LowercaseRoman, null), Is.EqualTo("iv"));
Assert.That(ListLevel.GetEffectiveValue(5, NumberStyle.Custom, customNumberStyleFormat), Is.EqualTo("005"));
```

### See Also {#see-also}

* enum [NumberStyle](../../../aspose.words/numberstyle/)
* class [ListLevel](../)
* namespace [Aspose.Words.Lists](../../../aspose.words.lists/)
* assembly [Aspose.Words](../../../)
