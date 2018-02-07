Welcome to the NancyFx.SSVE.Extender wiki!

With this NancyFx SSVE extender library, you can able to add new functionality to your exist SSVE pages.

## How to use?

First, you need to add the Referencies to NancyFx.SSVE.Extender.  Next, in your Bootstrap.cs add this code snippet:
```csharp
using NancyFx.SSVE.Extender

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