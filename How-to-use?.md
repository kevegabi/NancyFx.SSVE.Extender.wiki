## First steps

First, you need to add the Referencies to NancyFx.SSVE.Extender.  
Next, in your Bootstrap.cs add this code snippet:
```csharp
using NancyFx.SSVE.Extender
.
.
.
protected override void ConfigureApplicationContainer(TinyIoCContainer container)
        {
            base.ConfigureApplicationContainer(container);

            // Register the custom/additional processors/matchers for our view
            // rendering within the SSVE
            container
                .Register<IEnumerable<ISuperSimpleViewEngineMatcher>>(
                    (c, p) =>
                    {
                        return new List<ISuperSimpleViewEngineMatcher>()
                        {
                        // This matcher provides support for @Equal. tokens
                        new EqualTokenViewEngineMatcher()
                        };
                    });
        }
```

Now, you can use the @Equal in your HTML files. Example:

```html
                                <label for="AddressTypeId">Address type:</label>
                                <select class="form-control" id="AddressTypeId" name="AddressTypeId" form="cim">
                                    @Each.addressType
                                    <option value="@Current.Key" @Equal.@Current.Key|@Model.cimek.AddressTypeId|selected >@Current.Value</option>
                                    @EndEach
                                </select>

```