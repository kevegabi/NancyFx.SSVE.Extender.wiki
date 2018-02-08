## @ObfuscateLink e-mail address

This example obfuscate the **Model.Users.EmailAddress**:

C# classes:
```csharp
public class UserData
{
 public string Name {get; set;}
 public string EmailAddress {get; set;}
}

.
.
.
   Get["/"] = parameters =>
   {
     var Users = new List<UserData>();
     Users.Add(new User() {Name = "John Doe", EmailAddress = "johndoe@examples.com"});
     Users.Add(new User() {Name = "Ru Paul", EmailAddress = "rupaul@microsoft.com"});
     var model = new { User };
     return View["address", model];
   };
```
HTML code:

```html
@Each.Users
<label for="Email">Email:</label>
<a href="mailto:@ObfuscateLink.@Current.EmailAddress;" id="Email" name="Email" form="cim">@Current.EmailAddress</a>
 @EndEach
```

## Obfuscate link
This example obfuscate static link.

HTML code:
```html
<div>
<a href="@ObfuscateLink./secret/hypersecret/link;"> - Extra Secret link-</a>
</div>
```