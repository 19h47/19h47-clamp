# @19h47/clamp

> **Deprecated.** Use `Math.min(Math.max(value, min), max)`, or CSS `clamp()` for styles.

**@19h47/clamp** is a small module to clamp a number between an upper and lower bound.

```javascript
import clamp from '@19h47/clamp';

clamp(100, 0, 50); // 50
```

## Test

```bash
pnpm test
```

## Migration from 1.x

- The UMD build exposes the default export directly: `require('@19h47/clamp')` and the `clamp` global give the function itself, without `.default`.
- The build files are renamed: `dist/main.js` becomes `dist/clamp.js` (ES module) and `dist/clamp.umd.cjs` (UMD). Import the package by its name rather than by a file path.
