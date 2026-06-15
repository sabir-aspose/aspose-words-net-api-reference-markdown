---
title: "GroupName"
second_title: "Aspose.Words for .NET"
description: "Discover how to effectively use the GroupName property to replace captured groups in your matches with custom strings. Enhance your string manipulation skills!"
type: docs
url: "/net/aspose.words.replacing/replacingargs/groupname/"
source_url: "https://reference.aspose.com/words/net/aspose.words.replacing/replacingargs/groupname/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:48:49+00:00"
---
## ReplacingArgs.GroupName property {#replacingargsgroupname-property}

Identifies, by name, a captured group in the [`Match`](../match/) that is to be replaced with the [`Replacement`](../replacement/) string.

```csharp
public string GroupName { get; set; }
```

## Remarks {#remarks}

When group name is `null`, [`GroupIndex`](../groupindex/) is used to identify the group.

Default is `null`.

## Examples {#examples}

Shows how to apply a different font to new content via FindReplaceOptions.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Font.Name = "Arial";
builder.Writeln("Numbers that the find-and-replace operation will convert to hexadecimal and highlight:\n" +
                "123, 456, 789 and 17379.");

// We can use a "FindReplaceOptions" object to modify the find-and-replace process.
FindReplaceOptions options = new FindReplaceOptions();

// Set the "HighlightColor" property to a background color that we want to apply to the operation's resulting text.
options.ApplyFont.HighlightColor = Color.LightGray;

NumberHexer numberHexer = new NumberHexer();
options.ReplacingCallback = numberHexer;

int replacementCount = doc.Range.Replace(new Regex("[0-9]+"), "", options);

Console.WriteLine(numberHexer.GetLog());

Assert.That(replacementCount, Is.EqualTo(4));
Assert.That(doc.GetText().Trim(), Is.EqualTo("Numbers that the find-and-replace operation will convert to hexadecimal and highlight:\r" +
                "0x7B, 0x1C8, 0x315 and 0x43E3."));
Assert.That(doc.GetChildNodes(NodeType.Run, true).OfType<Run>()
        .Count(r => r.Font.HighlightColor.ToArgb() == Color.LightGray.ToArgb()), Is.EqualTo(4));
```

Shows how to apply a different font to new content via FindReplaceOptions (NumberHexer).

```csharp
/// <summary>
/// Replaces numeric find-and-replacement matches with their hexadecimal equivalents.
/// Maintains a log of every replacement.
/// </summary>
private class NumberHexer : IReplacingCallback
{
    public ReplaceAction Replacing(ReplacingArgs args)
    {
        mCurrentReplacementNumber++;

        int number = Convert.ToInt32(args.Match.Value);

        args.Replacement = $"0x{number:X}";

        mLog.AppendLine($"Match #{mCurrentReplacementNumber}");
        mLog.AppendLine($"\tOriginal value:\t{args.Match.Value}");
        mLog.AppendLine($"\tReplacement:\t{args.Replacement}");
        mLog.AppendLine($"\tOffset in parent {args.MatchNode.NodeType} node:\t{args.MatchOffset}");

        mLog.AppendLine(string.IsNullOrEmpty(args.GroupName)
            ? $"\tGroup index:\t{args.GroupIndex}"
            : $"\tGroup name:\t{args.GroupName}");

        return ReplaceAction.Replace;
    }

    public string GetLog()
    {
        return mLog.ToString();
    }

    private int mCurrentReplacementNumber;
    private readonly StringBuilder mLog = new StringBuilder();
}
```

### See Also {#see-also}

* class [ReplacingArgs](../)
* namespace [Aspose.Words.Replacing](../../../aspose.words.replacing/)
* assembly [Aspose.Words](../../../)
