By default, SIMPLOO exposes the following functions and variables as globals.

They may look confusing when not used in context, please refer to the general usage articles on the wiki to see how they are used.

```lua
null = "NullVariable_WgVtlrvpP194T7wUWDWv2mjB" -- Parsed into nil value when assigned to a class member, use this to instantiate members with a nil value. The string is random in order to avoid accidental collisions with actual strings.

class(className, classOperation)

extends(parents)

namespace(namespaceName)

using(namespaceName)

as(newPath)
```
> The configuration variable [Expose Syntax](https://github.com/maurits150/simploo/wiki/Configuration#expose-syntax) (enabled by default) controls whether these functions are exposed or not. When this configuration option is disabled, the functions are available under the global simploo.syntax table.

> You can also manually enable or disable the simploo syntax globals in sections of your code by calling simploo.syntax.init() and simploo.syntax.destroy().
