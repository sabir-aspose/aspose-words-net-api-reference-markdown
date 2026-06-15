---
title: "Type"
second_title: "Aspose.Words for .NET"
description: "Discover the TextBoxControl Type property for Forms 2.0, enabling seamless control customization and enhancing user experience in your applications."
type: docs
url: "/net/aspose.words.drawing.ole/textboxcontrol/type/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.ole/textboxcontrol/type/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:20:40+00:00"
---
## TextBoxControl.Type property {#textboxcontroltype-property}

Gets type of Forms 2.0 control.

```csharp
public override Forms2OleControlType Type { get; }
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

* enum [Forms2OleControlType](../../forms2olecontroltype/)
* class [TextBoxControl](../)
* namespace [Aspose.Words.Drawing.Ole](../../../aspose.words.drawing.ole/)
* assembly [Aspose.Words](../../../)
