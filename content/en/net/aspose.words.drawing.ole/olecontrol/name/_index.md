---
title: "Name"
second_title: "Aspose.Words for .NET"
description: "Discover the OleControl Name property to easily manage your ActiveX control's name. Enhance functionality and streamline your development process today!"
type: docs
url: "/net/aspose.words.drawing.ole/olecontrol/name/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.ole/olecontrol/name/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:20:36+00:00"
---
## OleControl.Name property {#olecontrolname-property}

Gets or sets name of the ActiveX control.

```csharp
public string Name { get; set; }
```

## Examples {#examples}

Shows how to verify the properties of an ActiveX control.

```csharp
Document doc = new Document(MyDir + "ActiveX controls.docx");

Shape shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);
OleControl oleControl = shape.OleFormat.OleControl;

Assert.That(oleControl.Name, Is.EqualTo("CheckBox1"));

if (oleControl.IsForms2OleControl)
{
    Forms2OleControl checkBox = (Forms2OleControl)oleControl;
    Assert.That(checkBox.Caption, Is.EqualTo("First"));
    Assert.That(checkBox.Value, Is.EqualTo("0"));
    Assert.That(checkBox.Enabled, Is.EqualTo(true));
    Assert.That(checkBox.Type, Is.EqualTo(Forms2OleControlType.CheckBox));
    Assert.That(checkBox.ChildNodes, Is.EqualTo(null));
    Assert.That(checkBox.GroupName, Is.EqualTo(string.Empty));

    // Note, that you can't set GroupName for a Frame.
    checkBox.GroupName = "Aspose group name";
}
```

### See Also {#see-also}

* class [OleControl](../)
* namespace [Aspose.Words.Drawing.Ole](../../../aspose.words.drawing.ole/)
* assembly [Aspose.Words](../../../)
