# Installation

1. Install the npm package

```
npm install electron-dove
```

2. You need to install reflect-metadata package:

```
npm install reflect-metadata --save
```

and you must import it in every process that you're planning to use the library in (for example Main, Renderer or ChildProcess):

```
import "reflect-metadata";
```

3. You may want to use InversifyJS If you're planning to use built-in dependency injection.

```
npm install inversify
```

#### Typescript configuration

Enable these options in tsconfig.json.
```typescript
"emitDecoratorMetadata": true,
"experimentalDecorators": true,
```