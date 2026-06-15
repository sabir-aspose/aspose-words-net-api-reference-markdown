---
title: "InsertForms2OleControl"
second_title: "Aspose.Words for .NET"
description: "Effortlessly integrate Forms2OleControl with DocumentBuilder's InsertForms2OleControl method. Enhance your document functionality today!"
type: docs
url: "/net/aspose.words/documentbuilder/insertforms2olecontrol/"
source_url: "https://reference.aspose.com/words/net/aspose.words/documentbuilder/insertforms2olecontrol/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:05:53+00:00"
---
## DocumentBuilder.InsertForms2OleControl method {#documentbuilderinsertforms2olecontrol-method}

Inserts [`Forms2OleControl`](../../../aspose.words.drawing.ole/forms2olecontrol/) object into current position.

```csharp
public Shape InsertForms2OleControl(Forms2OleControl forms2OleControl)
```

### Return Value {#return-value}

[`Shape`](../../../aspose.words.drawing/shape/) object that contains passed [`Forms2OleControl`](../../../aspose.words.drawing.ole/forms2olecontrol/)

## Examples {#examples}

Shows how to insert ActiveX control.

```csharp
DocumentBuilder builder = new DocumentBuilder();

CommandButtonControl button1 = new CommandButtonControl();
Shape shape = builder.InsertForms2OleControl(button1);
Assert.That(button1.Type, Is.EqualTo(Forms2OleControlType.CommandButton));
```

### See Also {#see-also}

* property [OleFormat](../../../aspose.words.drawing/shape/oleformat/)
* property [OleControl](../../../aspose.words.drawing/oleformat/olecontrol/)
* class [Shape](../../../aspose.words.drawing/shape/)
* class [Forms2OleControl](../../../aspose.words.drawing.ole/forms2olecontrol/)
* class [DocumentBuilder](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
