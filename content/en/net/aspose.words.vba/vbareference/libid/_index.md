---
title: "LibId"
second_title: "Aspose.Words for .NET"
description: "Discover the VBA LibId property, effortlessly retrieve the Automation type library identifier with this essential guide for developers. Enhance your coding skills!"
type: docs
url: "/net/aspose.words.vba/vbareference/libid/"
source_url: "https://reference.aspose.com/words/net/aspose.words.vba/vbareference/libid/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:00:25+00:00"
---
## VbaReference.LibId property {#vbareferencelibid-property}

Gets a string value containing the identifier of an Automation type library.

```csharp
public abstract string LibId { get; }
```

## Remarks {#remarks}

Depending on reference type, the value of this property can be:

* a LibidReference specified at 2.1.1.8 LibidReference of [MS-OVBA]: [https://docs.microsoft.com/en-us/openspecs/office_file_formats/ms-ovba/3737ef6e-d819-4186-a5f2-6e258ddf66a5](https://docs.microsoft.com/en-us/openspecs/office_file_formats/ms-ovba/3737ef6e-d819-4186-a5f2-6e258ddf66a5)
* a ProjectReference specified at 2.1.1.12 ProjectReference of [MS-OVBA]: [https://docs.microsoft.com/en-us/openspecs/office_file_formats/ms-ovba/9a45ac1a-f1ff-4ebd-958e-537701aa8131](https://docs.microsoft.com/en-us/openspecs/office_file_formats/ms-ovba/9a45ac1a-f1ff-4ebd-958e-537701aa8131)

## Examples {#examples}

Shows how to get/remove an element from the VBA reference collection.

```csharp
const string brokenPath = @"X:\broken.dll";
Document doc = new Document(MyDir + "VBA project.docm");

VbaReferenceCollection references = doc.VbaProject.References;
Assert.That(references.Count, Is.EqualTo(5 ));

for (int i = references.Count - 1; i >= 0; i--)
{
    VbaReference reference = doc.VbaProject.References[i];
    string path = GetLibIdPath(reference);

    if (path == brokenPath)
        references.RemoveAt(i);
}
Assert.That(references.Count, Is.EqualTo(4 ));

references.Remove(references[1]);
Assert.That(references.Count, Is.EqualTo(3 ));

doc.Save(ArtifactsDir + "VbaProject.RemoveVbaReference.docm");
```

Shows how to get/remove an element from the VBA reference collection (GetLibIdPath).

```csharp
/// <summary>
/// Returns string representing LibId path of a specified reference. 
/// </summary>
private static string GetLibIdPath(VbaReference reference)
{
    switch (reference.Type)
    {
        case VbaReferenceType.Registered:
        case VbaReferenceType.Original:
        case VbaReferenceType.Control:
            return GetLibIdReferencePath(reference.LibId);
        case VbaReferenceType.Project:
            return GetLibIdProjectPath(reference.LibId);
        default:
            throw new ArgumentOutOfRangeException();
    }
}

/// <summary>
/// Returns path from a specified identifier of an Automation type library.
/// </summary>
private static string GetLibIdReferencePath(string libIdReference)
{
    if (libIdReference != null)
    {
        string[] refParts = libIdReference.Split('#');
        if (refParts.Length > 3)
            return refParts[3];
    }

    return "";
}

/// <summary>
/// Returns path from a specified identifier of an Automation type library.
/// </summary>
private static string GetLibIdProjectPath(string libIdProject)
{
    return libIdProject != null ? libIdProject.Substring(3) : "";
}
```

### See Also {#see-also}

* class [VbaReference](../)
* namespace [Aspose.Words.Vba](../../../aspose.words.vba/)
* assembly [Aspose.Words](../../../)
