---
title: "Width"
second_title: "Aspose.Words for .NET"
description: "Discover how to easily adjust the Width property of Forms2OleControl for precise control sizing in points. Enhance your UI design effortlessly!"
type: docs
url: "/net/aspose.words.drawing.ole/forms2olecontrol/width/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.ole/forms2olecontrol/width/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:20:29+00:00"
---
## Forms2OleControl.Width property {#forms2olecontrolwidth-property}

Gets or sets a width of the control in points.

```csharp
public double Width { get; set; }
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
