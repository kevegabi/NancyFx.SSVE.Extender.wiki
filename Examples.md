## @Equal within @Each 

This example compare **Model.Address.AddressTypeId** value with **@Current.Key** value within **@Each** cycle:

C# clasess:
```csharp
public class Address
{
 public string Country {get; set;}
 public string City {get; set;}
 public string Address {get; set;}
 public int AddressTypeId {get; set;}
}

.
.
.
   Get["/"] = parameters =>
   {
     Dictionary<Guid, string> addressType = new Dictionary<int, string>();
     addressType.Add(1,"Home");
     addressType.Add(2,"School");
     addressType.Add(3,"Office");
     var Adresses = ctx.Load<Address>();
     var model = new { addressType, Addresses };
     return View["address", model];
   };
```
HTML code:

```html
<label for="AddressTypeId">Address type:</label>
<select class="form-control" id="AddressTypeId" name="AddressTypeId" form="cim">
 @Each.addressType
 <option value="@Current.Key" @Equal.@Current.Key|@Model.Addresses.AddressTypeId|selected >@Current.Value</option>
 @EndEach
</select>
```

This code compare the **@Current.Key** to the **Modell.Address.AddressTypeId**. If equal, then it write the string: **selected**

## How to use @EqualNot?
This example compare the Model.User.UserName to _"Admin"_, and if not equal, disabled the button.
C# code:

```csharp
public class UserClass
{
 public int Id {get; set;}
 public string UserName {get; set;}
 public string[] Claims {get; set;}
}
.
.
.
   Get["/"] = parameters =>
   {
     var User = new UserClass() {Id = 1, UserName="Peter"};
     var model = new { User };
     return View["user", model];
   };


```

HTML code:
```html
<div>
<button class="btn btn-lg btn-primary" id="Edit" name="Edit" form="UserEdit" @EqualNot.@Model.User.UserName|Admin|disabled >Only Admin</button>
</div>
```