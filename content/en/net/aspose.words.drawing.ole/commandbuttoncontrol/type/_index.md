---
title: "Type"
second_title: "Aspose.Words for .NET"
description: "Discover the CommandButtonControl Type property to easily access Forms 2.0 control types, enhancing your application's functionality and user experience."
type: docs
url: "/net/aspose.words.drawing.ole/commandbuttoncontrol/type/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.ole/commandbuttoncontrol/type/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:20:19+00:00"
---
## CommandButtonControl.Type property {#commandbuttoncontroltype-property}

Gets type of Forms 2.0 control.

```csharp
public override Forms2OleControlType Type { get; }
```

## Examples {#examples}

Shows how to insert ActiveX control.

```csharp
DocumentBuilder builder = new DocumentBuilder();

CommandButtonControl button1 = new CommandButtonControl();
Shape shape = builder.InsertForms2OleControl(button1);
Assert.That(button1.Type, Is.EqualTo(Forms2OleControlType.CommandButton));
```

### See Also {#see-also}

* enum [Forms2OleControlType](../../forms2olecontroltype/)
* class [CommandButtonControl](../)
* namespace [Aspose.Words.Drawing.Ole](../../../aspose.words.drawing.ole/)
* assembly [Aspose.Words](../../../)
