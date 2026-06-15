---
title: "HtmlControlType"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.HtmlControlType enum for seamless import of HTML input and select elements, enhancing your document processing capabilities."
type: docs
url: "/net/aspose.words.loading/htmlcontroltype/"
source_url: "https://reference.aspose.com/words/net/aspose.words.loading/htmlcontroltype/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:40:43+00:00"
---
## HtmlControlType enumeration {#htmlcontroltype-enumeration}

Type of document nodes that represent <input> and <select> elements imported from HTML.

```csharp
public enum HtmlControlType
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| FormField | `0` | A form field. |
| StructuredDocumentTag | `1` | A structured document tag |

## Examples {#examples}

Shows how to set preferred type of document nodes that will represent imported <input> and <select> elements.

```csharp
const string html = @"
    <html>
        <select name='ComboBox' size='1'>
            <option value='val1'>item1</option>
            <option value='val2'></option>
        </select>
    </html>
";

HtmlLoadOptions htmlLoadOptions = new HtmlLoadOptions();
htmlLoadOptions.PreferredControlType = HtmlControlType.StructuredDocumentTag;

Document doc = new Document(new MemoryStream(Encoding.UTF8.GetBytes(html)), htmlLoadOptions);
NodeCollection nodes = doc.GetChildNodes(NodeType.StructuredDocumentTag, true);

StructuredDocumentTag tag = (StructuredDocumentTag) nodes[0];
```

### See Also {#see-also}

* namespace [Aspose.Words.Loading](../../aspose.words.loading/)
* assembly [Aspose.Words](../../)
