## How to use NancyFx.SSVE.Extender?

### 1. Step
Add the Nancy.SSVE.Extender.dll to your project References.

### 2. Step
Add the ConfigureApplicationContainer in your Bootstrap.cs:

```csharp
using NancyFx.SSVE.Extender
.
.
.
protected override void ConfigureApplicationContainer(TinyIoCContainer container)
 {
    base.ConfigureApplicationContainer(container);
    // Register the custom/additional processors/matchers for our view rendering within the SSVE
     container
      .Register<IEnumerable<ISuperSimpleViewEngineMatcher>>(
       (c, p) =>
       {
         return new List<ISuperSimpleViewEngineMatcher>()
         {
          // This matcher provides support for @Equal. tokens
          new EqualTokenViewEngineMatcher(),
          // This matcher provides support for @ObfuscateLink. tokens
          new ObfuscateLinkTokenViewEngineMatcher(),
         };
       });
 }
```

Now, you can use the **@Equal** or **@EqualNot** **@ObfuscateLink** in your HTML files. 