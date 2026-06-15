---
title: "UserInitials"
second_title: "Aspose.Words for .NET"
description: "Access and customize the FieldUserInitials property to effortlessly manage user initials, enhancing personalization and user experience."
type: docs
url: "/net/aspose.words.fields/fielduserinitials/userinitials/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fielduserinitials/userinitials/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:36:08+00:00"
---
## FieldUserInitials.UserInitials property {#fielduserinitialsuserinitials-property}

Gets or sets the current user’s initials.

```csharp
public string UserInitials { get; set; }
```

## Examples {#examples}

Shows how to use the USERINITIALS field.

```csharp
Document doc = new Document();

// Create a UserInformation object and set it as the source of user information for any fields that we create.
UserInformation userInformation = new UserInformation();
userInformation.Initials = "J. D.";
doc.FieldOptions.CurrentUser = userInformation;

// Create a USERINITIALS field to display the current user's initials,
// taken from the UserInformation object we created above.
DocumentBuilder builder = new DocumentBuilder(doc);
FieldUserInitials fieldUserInitials = (FieldUserInitials)builder.InsertField(FieldType.FieldUserInitials, true);
Assert.That(fieldUserInitials.Result, Is.EqualTo(userInformation.Initials));

Assert.That(fieldUserInitials.GetFieldCode(), Is.EqualTo(" USERINITIALS "));
Assert.That(fieldUserInitials.Result, Is.EqualTo("J. D."));

// We can set this property to get our field to override the value currently stored in the UserInformation object. 
fieldUserInitials.UserInitials = "J. C.";
fieldUserInitials.Update();

Assert.That(fieldUserInitials.GetFieldCode(), Is.EqualTo(" USERINITIALS  \"J. C.\""));
Assert.That(fieldUserInitials.Result, Is.EqualTo("J. C."));

// This does not affect the value in the UserInformation object.
Assert.That(doc.FieldOptions.CurrentUser.Initials, Is.EqualTo("J. D."));

doc.UpdateFields();
doc.Save(ArtifactsDir + "Field.USERINITIALS.docx");
```

### See Also {#see-also}

* class [FieldUserInitials](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
