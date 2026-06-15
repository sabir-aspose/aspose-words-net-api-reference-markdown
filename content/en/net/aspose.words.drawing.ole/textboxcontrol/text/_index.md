---
title: "Text"
second_title: "Aspose.Words for .NET"
description: "Manage the TextBoxControl's text easily\u2014get or set its content for seamless user interaction and enhanced functionality in your application."
type: docs
url: "/net/aspose.words.drawing.ole/textboxcontrol/text/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.ole/textboxcontrol/text/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:20:39+00:00"
---
## TextBoxControl.Text property {#textboxcontroltext-property}

Gets or sets a text of the control.

```csharp
public string Text { get; set; }
```

## Examples {#examples}

Shows how to change text of the TextBox OLE control.

```csharp
Document doc = new Document(MyDir + "Textbox control.docm");

Shape shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);
TextBoxControl textBoxControl = (TextBoxControl)shape.OleFormat.OleControl;
Assert.That(textBoxControl.Text, Is.EqualTo("Aspose.Words test"));

textBoxControl.Text = "Updated text";
Assert.That(textBoxControl.Text, Is.EqualTo("Updated text"));
Assert.That(textBoxControl.Type, Is.EqualTo(Forms2OleControlType.Textbox));
```

### See Also {#see-also}

* class [TextBoxControl](../)
* namespace [Aspose.Words.Drawing.Ole](../../../aspose.words.drawing.ole/)
* assembly [Aspose.Words](../../../)
