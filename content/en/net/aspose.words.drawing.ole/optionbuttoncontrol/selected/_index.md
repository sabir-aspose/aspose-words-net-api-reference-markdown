---
title: "Selected"
second_title: "Aspose.Words for .NET"
description: "Manage your OptionButtonControl with ease! Set or get its selected state with a simple boolean value for seamless user interaction."
type: docs
url: "/net/aspose.words.drawing.ole/optionbuttoncontrol/selected/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.ole/optionbuttoncontrol/selected/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:20:37+00:00"
---
## OptionButtonControl.Selected property {#optionbuttoncontrolselected-property}

Gets or sets a boolean value indicating either this [`OptionButtonControl`](../) is selected or not.

```csharp
public bool Selected { get; set; }
```

## Remarks {#remarks}

Note, this property allows you to select multiple items in a group of [`OptionButtonControl`](../) with the same [`GroupName`](../../forms2olecontrol/groupname/). It is up to you to take care of deselecting a previously selected item when you make this [`OptionButtonControl`](../) selected.

## Examples {#examples}

Shows how to select radio button.

```csharp
Document doc = new Document(MyDir + "Radio buttons.docx");

Shape shape1 = (Shape)doc.GetChild(NodeType.Shape, 0, true);
OptionButtonControl optionButton1 = (OptionButtonControl)shape1.OleFormat.OleControl;
// Deselect selected first item.
optionButton1.Selected = false;

Shape shape2 = (Shape)doc.GetChild(NodeType.Shape, 1, true);
OptionButtonControl optionButton2 = (OptionButtonControl)shape2.OleFormat.OleControl;
// Select second option button.
optionButton2.Selected = true;

Assert.That(optionButton1.Type, Is.EqualTo(Forms2OleControlType.OptionButton));
Assert.That(optionButton2.Type, Is.EqualTo(Forms2OleControlType.OptionButton));

doc.Save(ArtifactsDir + "Shape.SelectRadioControl.docx");
```

### See Also {#see-also}

* class [OptionButtonControl](../)
* namespace [Aspose.Words.Drawing.Ole](../../../aspose.words.drawing.ole/)
* assembly [Aspose.Words](../../../)
