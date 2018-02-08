With ObfuscateLinkTokenViewEngineMatcher you can obfuscate link, e-mail addresses.
If you want to hide a link or e-mail, use the **@ObfuscateLink**.

Usage:
`@ObfuscateLink.@PlainText;`

Typical use:
```html
<a href="mailto: @@ObfuscateLink.@Model.EmailAddress;">Contact Us!</a>
```

Check the detailed example here: [[@ObfuscateLink examples]]