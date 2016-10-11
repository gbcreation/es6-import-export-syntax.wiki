# ES6 module export and import syntax

## Module export syntax

### Variable export statements

#### Export uninitialized variables

```es6
// module.js
export var foo;
```

```es6
// main.js
import {foo} from './module.js';
console.log(foo);
```

Result:
```
undefined
```

#### Export numeric variables

```es6
// module.js
export var foo = 1;
export var bar = 1.0;
```

```es6
// main.js
import {foo, bar} from './module.js';
console.log(foo, bar);
```

Result:
```
1 1.1
```

#### Export string variables

```es6
// module.js
export var all = "World";
export var greeter = `Hello ${all}!`; // template string
```

```es6
// main.js
import {all, greeter} from './module.js';
console.log(all, greeter);
```

Result:
```
World Hello World!
```

