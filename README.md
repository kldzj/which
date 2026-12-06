# @kldzj/which

> [!WARNING]
> **Deprecated.** This package is no longer maintained and will get no fixes. Use
> [`which`](https://www.npmjs.com/package/which), the package npm itself uses. Version 1.0.1 still installs and works.

## Switching to `which`

```sh
npm install which
npm install --save-dev @types/which # for TypeScript
```

`which` 7 needs Node.js 22.22.2+, 24.15+ or 26+. On older Node (20.17 or later), install `which@6`: it has the same
code and API.

Without `nothrow`, `which()` rejects and `which.sync()` throws an `ENOENT` error when the command is not found, where
this package returned `null`.

Before:

```ts
import { which } from '@kldzj/which';

const ffmpeg = await which('ffmpeg'); // string | null
const node = which.sync('node');
```

After:

```ts
import which from 'which';

const ffmpeg = await which('ffmpeg', { nothrow: true }); // string | null
const node = which.sync('node', { nothrow: true });
```

| @kldzj/which                                    | `which`                                                         |
| ----------------------------------------------- | --------------------------------------------------------------- |
| `await which(cmd)`                              | `await which(cmd, { nothrow: true })`                           |
| `whichSync(cmd)`, `which.sync(cmd)`             | `which.sync(cmd, { nothrow: true })`                            |
| `{ paths: [dir] }`, searched before `PATH`      | `{ path: [dir, process.env.PATH].join(delimiter) }`              |
| `{ exeExt: ['.xyz'] }`, on every platform       | `{ pathExt: '…' }`, on Windows only (it replaces `PATHEXT`)     |
| —                                               | `{ all: true }` returns every match                             |

`delimiter` comes from `node:path`. `which`'s `path` option replaces `PATH` rather than adding to it, so add
`process.env.PATH` yourself if you still want it searched.

## 1.x documentation (deprecated)

A [`which (1)`](https://linux.die.net/man/1/which)-like utility.

Returns the single first instance of the command executable that can be found, and null otherwise.

### Usage

```typescript
// async (promise)
import { which } from '@kldzj/which';

const ffmpegPath = await which('ffmpeg');

// sync (import as you prefer)
import { which, whichSync } from '@kldzj/which';

const nodePath = which.sync('node');
const samePath = whichSync('node');
```

### Options

```typescript
import { join } from 'path';
import { which } from '@kldzj/which';

const path = await which('executable', {
  // pass additional paths to search in
  paths: [join(__dirname, 'bin')],
  // pass additional extensions to search for
  exeExt: ['.xyz'],
});
```
