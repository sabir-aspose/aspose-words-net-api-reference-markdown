---
title: "CommandButtonControl"
second_title: "Aspose.Words for .NET"
description: "Discover the CommandButtonControl constructor. Effortlessly create and customize buttons for your applications with this powerful class instance."
type: docs
url: "/net/aspose.words.drawing.ole/commandbuttoncontrol/commandbuttoncontrol/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.ole/commandbuttoncontrol/commandbuttoncontrol/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:20:18+00:00"
---
## CommandButtonControl constructor {#commandbuttoncontrol-constructor}

Initializes a new instance of [`CommandButtonControl`](../) class.

```csharp
public CommandButtonControl()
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

* class [CommandButtonControl](../)
* namespace [Aspose.Words.Drawing.Ole](../../../aspose.words.drawing.ole/)
* assembly [Aspose.Words](../../../)
