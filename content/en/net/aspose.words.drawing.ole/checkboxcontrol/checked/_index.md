---
title: "Checked"
second_title: "Aspose.Words for .NET"
description: "Discover the CheckBoxControl Checked property, easily manage checkbox states with a simple boolean value. Default is false for optimal control."
type: docs
url: "/net/aspose.words.drawing.ole/checkboxcontrol/checked/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.ole/checkboxcontrol/checked/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:20:16+00:00"
---
## CheckBoxControl.Checked property {#checkboxcontrolchecked-property}

Gets or sets a boolean value indicating either this [`CheckBoxControl`](../) is checked or not. The default value is `false`.

```csharp
public bool Checked { get; set; }
```

## Examples {#examples}

Shows how to change state of the CheckBox control.

```csharp
Document doc = new Document(MyDir + "ActiveX controls.docx");

Shape shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);
CheckBoxControl checkBoxControl = (CheckBoxControl)shape.OleFormat.OleControl;
checkBoxControl.Checked = true;

Assert.That(checkBoxControl.Checked, Is.EqualTo(true));
Assert.That(checkBoxControl.Type, Is.EqualTo(Forms2OleControlType.CheckBox));
```

### See Also {#see-also}

* class [CheckBoxControl](../)
* namespace [Aspose.Words.Drawing.Ole](../../../aspose.words.drawing.ole/)
* assembly [Aspose.Words](../../../)
