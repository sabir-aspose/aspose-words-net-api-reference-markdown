---
title: "UserName"
second_title: "Aspose.Words for .NET"
description: "Manage the current user's name effortlessly with the FieldUserName property. Enhance user experience and personalize interactions seamlessly."
type: docs
url: "/net/aspose.words.fields/fieldusername/username/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldusername/username/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:36:10+00:00"
---
## FieldUserName.UserName property {#fieldusernameusername-property}

Gest or sets the current user’s name.

```csharp
public string UserName { get; set; }
```

## Examples {#examples}

Shows how to use the USERNAME field.

```csharp
Document doc = new Document();

// Create a UserInformation object and set it as the source of user information for any fields that we create.
UserInformation userInformation = new UserInformation();
userInformation.Name = "John Doe";
doc.FieldOptions.CurrentUser = userInformation;

DocumentBuilder builder = new DocumentBuilder(doc);

// Create a USERNAME field to display the current user's name,
// taken from the UserInformation object we created above.
FieldUserName fieldUserName = (FieldUserName)builder.InsertField(FieldType.FieldUserName, true);
Assert.That(fieldUserName.Result, Is.EqualTo(userInformation.Name));

Assert.That(fieldUserName.GetFieldCode(), Is.EqualTo(" USERNAME "));
Assert.That(fieldUserName.Result, Is.EqualTo("John Doe"));

// We can set this property to get our field to override the value currently stored in the UserInformation object. 
fieldUserName.UserName = "Jane Doe";
fieldUserName.Update();

Assert.That(fieldUserName.GetFieldCode(), Is.EqualTo(" USERNAME  \"Jane Doe\""));
Assert.That(fieldUserName.Result, Is.EqualTo("Jane Doe"));

// This does not affect the value in the UserInformation object.
Assert.That(doc.FieldOptions.CurrentUser.Name, Is.EqualTo("John Doe"));

doc.UpdateFields();
doc.Save(ArtifactsDir + "Field.USERNAME.docx");
```

### See Also {#see-also}

* class [FieldUserName](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
