---
title: "AcceptStart"
second_title: "Aspose.Words for .NET"
description: "Discover the GroupShape AcceptStart method to seamlessly welcome visitors and enhance their experience from the very start of your application."
type: docs
url: "/net/aspose.words.drawing/groupshape/acceptstart/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/groupshape/acceptstart/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:21:30+00:00"
---
## GroupShape.AcceptStart method {#groupshapeacceptstart-method}

Accepts a visitor for visiting the start of the GroupShape.

```csharp
public override VisitorAction AcceptStart(DocumentVisitor visitor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| visitor | DocumentVisitor | The document visitor. |

### Return Value {#return-value}

The action to be taken by the visitor.

## Examples {#examples}

Shows how to create a group of shapes, and print its contents using a document visitor.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// If you need to create "NonPrimitive" shapes, such as SingleCornerSnipped, TopCornersSnipped, DiagonalCornersSnipped,
// TopCornersOneRoundedOneSnipped, SingleCornerRounded, TopCornersRounded, DiagonalCornersRounded
// please use DocumentBuilder.InsertShape methods.
Shape balloon = new Shape(doc, ShapeType.Balloon)
{
    Width = 200,
    Height = 200,
    Stroke = { Color = Color.Red }
};

Shape cube = new Shape(doc, ShapeType.Cube)
{
    Width = 100,
    Height = 100,
    Stroke = { Color = Color.Blue }
};

GroupShape group = new GroupShape(doc);
group.AppendChild(balloon);
group.AppendChild(cube);

Assert.That(group.IsGroup, Is.True);

builder.InsertNode(group);

ShapeGroupPrinter printer = new ShapeGroupPrinter();
group.Accept(printer);

Console.WriteLine(printer.GetText());
```

Shows how to create a group of shapes, and print its contents using a document visitor (ShapeGroupPrinter).

```csharp
/// <summary>
/// Prints the contents of a visited shape group to the console.
/// </summary>
public class ShapeGroupPrinter : DocumentVisitor
{
    public ShapeGroupPrinter()
    {
        mBuilder = new StringBuilder();
    }

    public string GetText()
    {
        return mBuilder.ToString();
    }

    public override VisitorAction VisitGroupShapeStart(GroupShape groupShape)
    {
        mBuilder.AppendLine("Shape group started:");
        return VisitorAction.Continue;
    }

    public override VisitorAction VisitGroupShapeEnd(GroupShape groupShape)
    {
        mBuilder.AppendLine("End of shape group");
        return VisitorAction.Continue;
    }

    public override VisitorAction VisitShapeStart(Shape shape)
    {
        mBuilder.AppendLine("\tShape - " + shape.ShapeType + ":");
        mBuilder.AppendLine("\t\tWidth: " + shape.Width);
        mBuilder.AppendLine("\t\tHeight: " + shape.Height);
        mBuilder.AppendLine("\t\tStroke color: " + shape.Stroke.Color);
        mBuilder.AppendLine("\t\tFill color: " + shape.Fill.ForeColor);
        return VisitorAction.Continue;
    }

    public override VisitorAction VisitShapeEnd(Shape shape)
    {
        mBuilder.AppendLine("\tEnd of shape");
        return VisitorAction.Continue;
    }

    private readonly StringBuilder mBuilder;
}
```

### See Also {#see-also}

* enum [VisitorAction](../../../aspose.words/visitoraction/)
* class [DocumentVisitor](../../../aspose.words/documentvisitor/)
* class [GroupShape](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
