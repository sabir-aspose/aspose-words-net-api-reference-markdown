---
title: "Height"
second_title: "Aspose.Words for .NET"
description: "Adjust the Forms2OleControl's height property effortlessly in points for optimal display and functionality. Enhance your UI with precise control dimensions!"
type: docs
url: "/net/aspose.words.drawing.ole/forms2olecontrol/height/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.ole/forms2olecontrol/height/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:20:26+00:00"
---
## Forms2OleControl.Height property {#forms2olecontrolheight-property}

Gets or sets a height of the control in points.

```csharp
public double Height { get; set; }
```

## Examples {#examples}

Shows how to set properties for ActiveX control.

```csharp
Document doc = new Document(MyDir + "ActiveX controls.docx");

Shape shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);
Forms2OleControl oleControl = (Forms2OleControl)shape.OleFormat.OleControl;
oleControl.ForeColor = Color.FromArgb(0x17, 0xE1, 0x35);
oleControl.BackColor = Color.FromArgb(0x33, 0x97, 0xF4);
oleControl.Height = 100.54;
oleControl.Width = 201.06;
```

### See Also {#see-also}

* class [Forms2OleControl](../)
* namespace [Aspose.Words.Drawing.Ole](../../../aspose.words.drawing.ole/)
* assembly [Aspose.Words](../../../)
