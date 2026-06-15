---
title: "VisitShapeEnd"
second_title: "Aspose.Words for .NET"
description: "Explore the DocumentVisitor VisitShapeEnd method, essential for managing shape enumeration in your applications. Enhance your coding efficiency today!"
type: docs
url: "/net/aspose.words/documentvisitor/visitshapeend/"
source_url: "https://reference.aspose.com/words/net/aspose.words/documentvisitor/visitshapeend/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:07:11+00:00"
---
## DocumentVisitor.VisitShapeEnd method {#documentvisitorvisitshapeend-method}

Called when enumeration of a shape has ended.

```csharp
public virtual VisitorAction VisitShapeEnd(Shape shape)
```

| Parameter | Type | Description |
| --- | --- | --- |
| shape | Shape | The object that is being visited. |

### Return Value {#return-value}

A [`VisitorAction`](../../visitoraction/) value that specifies how to continue the enumeration.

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

* enum [VisitorAction](../../visitoraction/)
* class [Shape](../../../aspose.words.drawing/shape/)
* class [DocumentVisitor](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
