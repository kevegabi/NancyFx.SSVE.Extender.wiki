With @EqualTokenViewEngineMatcher you can check two parameter equality, and if it's (not) equal, return a prespecified string.

Usage:
`@Equal(Not).LeftItem|RightItem|ResultString;`

Typical use (if the user hasn't **Admin** right):
```html
<button name="Delete" @EqualNot.@Model.UserRight|Admin|disabled;>Delete</button>
```

Check the detailed example here: [[@Equal examples]]