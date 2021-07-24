## 📖 Preamble
Extensions were made in aim to expand `crayon.js` functionality on the low level without need to spend time creating custom types and doing some weird stuff.
Extensions can be enabled and mixed (with autocompletion) very easily.

## Official extension list
| Name          | Package name             | Github repo                                         | Purpose                                 |
|---------------|------------------------- | --------------------------------------------------- |---------------------------------------- |
| CSS Keywords  | @crayon.js/keywords      | [click](https://github.com/crayon-js/keywords)      | CSS Keywords styles                     |
| Color Support | @crayon.js/color-support | [click](https://github.com/crayon-js/color-support) | Detect terminal color support           |
| Chalk Aliases | @crayon.js/chalk-aliases | [click](https://github.com/crayon-js/chalk-aliases) | Full Chalk API compatibility for crayon |


## Usage
Simply import extension package and it'll extend crayon instance **globally**. <br />
You can use multiple at once, but to get full typescript support you need to create custom type.
```ts
import cleanCrayon from 'crayon.js'
import keywords from '@crayon.js/keywords'
import chalkAliases from '@crayon.js/chalk-aliases'

// Mixing extensions
type CrayonAll = typeof cleanCrayon & typeof keywords & typeof chalkAliases
const crayon = cleanCrayon as CrayonAll

cleanCrayon.redBright('oops') // chalkAliases alias, it'll work, however intellisense will throw error

chalkAliases.redBright('nice') // chalkAliases alias, it'll work with intellisense
keywords.olive('cool') // keywords style, it'll work with intellisense

crayon.red('sup') // default chalk alias, works just fine
crayon.redBright('it works') // chalkAliases alias, it'll work with intellisense
crayon.olive('wow') // keywords style, it'll work with intellisense
```