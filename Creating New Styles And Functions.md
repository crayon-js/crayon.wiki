## 📖 Preamble
You can easily add your own styles and style functions to crayon.js with built in functions. <br />
Extensions are applied globally to crayon instance and they don't automatically extend typings thus you need to create your own.

## Extending Styles
### Creating Aliases
You can use `addStyleAlias` or `addStyleAliases` functions to add aliases to existing styles.
```ts
import crayon, { addStyleAlias, addStyleAliases } from 'crayon.js';

addStyleAliases({
	gray: 'lightBlack',
	bgGray: 'bgLightBlack',
});

addStyleAlias('grey', 'lightBlack');
```

### Creating New Styles
For that you can use `addStyle` and `addStyles` functions.
```ts
import crayon, { addStyle, addStyles } from 'crayon.js';

addStyles({
	darkBlue: '\x1b[38;2;0;0;139m',
	floralWhite: '\x1b[38;2;255;250;240m',
});

addStyle('darkRed', '\x1b[38;2;139;0;0m');
```


### Extending Style Functions
To add new style functions you can use `addStyleFunction` and `addStyleFunctions` functions.
```ts
import crayon, { addStyleFunction, addStyleFunctions } from 'crayon.js';

addStyleFunctions({
	alwaysGreen(suffix: string) {
		return `\x1b[38;0;200;0m${suffix}`
	},
});

addStyleFunction('alwaysBlue', (prefix: string) => `${prefix}\x1b[38;0;0;200m`);
```


## Creating crayon typings
You can create new Crayon type which can be easily extended.
You can import Crayon type which takes three generic type variables:
 - `S` - Styles which takes literal template e.g. `'veryGreen' | 'darkishBlue'`
 - `F` - Functions which also takes literal template, the difference is that those calls will be callable e.g. `'ansi256' | 'somethingMore'`
 - `O` - Object which takes object, this way you can expand functions with their own extended typings. e.g. `{ func: (arg1: number) => string }`

Here is example of crayon.js extension
```ts
import oldCrayon, { addStyle, addStyleAliases, addStyleFunctions } from 'crayon.js';
import { Crayon } from 'crayon.js/lib/types'; // Crayon<S, F, O>

type extendedStyles = 'kindaBlue' | 'gray' | 'bgGray';
type extendedFunctions = 'justGreen';
type extendedObject = {
	alwaysBlue: (prefix: string) => string
}
const crayon = oldCrayon as unknown as Crayon<extendedStyles, extendedFunctions, extendedObject>

addStyle('kindaBlue', '\x1b[38;30;30;200m');

addStyleAliases({
	gray: 'lightBlack',
	bgGray: 'bgLightBlack',
});

addStyleFunctions({
	alwaysBlue(prefix: string) {
		return `${prefix}\x1b[38;0;0;200m`;
	},
	justGreen() {
		return '\x1b[38;0;255;0';
	}
});
```
