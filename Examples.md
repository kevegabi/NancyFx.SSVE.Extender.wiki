## Compare model value within **@Each** cycle:

```html
<label for="AddressTypeId">Address type:</label>
<select class="form-control" id="AddressTypeId" name="AddressTypeId" form="cim">
 @Each.addressType
 <option value="@Current.Key" @Equal.@Current.Key|@Model.Addresses.AddressTypeId|selected >@Current.Value</option>
 @EndEach
</select>

```

This code compare the **@Current.Key** to the **Modell.Address.AddressTypeId**. If equal, then it write the string: **selected**

## Compare model value, and if not equal, disable the button