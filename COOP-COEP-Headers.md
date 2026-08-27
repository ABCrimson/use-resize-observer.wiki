# COOP/COEP Headers

> **Required for Worker mode** — enabling `crossOriginIsolated`

---

## Why Headers Are Needed

`SharedArrayBuffer` is only available when `crossOriginIsolated === true`. This requires two HTTP headers:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

## Server Configuration

### Vite

```typescript
// vite.config.ts
export default defineConfig({
  server: {
    headers: {
      'Cross-Origin-Opener-Policy': 'same-origin',
      'Cross-Origin-Embedder-Policy': 'require-corp',
    },
  },
});
```

### Next.js

```typescript
// next.config.ts
const nextConfig = {
  async headers() {
    return [{
      source: '/(.*)',
      headers: [
        { key: 'Cross-Origin-Opener-Policy', value: 'same-origin' },
        { key: 'Cross-Origin-Embedder-Policy', value: 'require-corp' },
      ],
    }];
  },
};
export default nextConfig;
```

### Nginx

```nginx
add_header Cross-Origin-Opener-Policy same-origin;
add_header Cross-Origin-Embedder-Policy require-corp;
```

### Apache

```apache
Header set Cross-Origin-Opener-Policy "same-origin"
Header set Cross-Origin-Embedder-Policy "require-corp"
```

### Vercel

```json
{
  "headers": [{
    "source": "/(.*)",
    "headers": [
      { "key": "Cross-Origin-Opener-Policy", "value": "same-origin" },
      { "key": "Cross-Origin-Embedder-Policy", "value": "require-corp" }
    ]
  }]
}
```

### Cloudflare Workers

```typescript
export default {
  async fetch(request: Request): Promise<Response> {
    const response = await fetch(request);
    const headers = new Headers(response.headers);
    headers.set('Cross-Origin-Opener-Policy', 'same-origin');
    headers.set('Cross-Origin-Embedder-Policy', 'require-corp');
    return new Response(response.body, { ...response, headers });
  },
};
```

## Checking Status

```javascript
console.log(crossOriginIsolated); // true = SAB available
```

## Third-Party Resources

`require-corp` blocks cross-origin resources that don't opt in. If you load third-party images/scripts, they need:

```
Cross-Origin-Resource-Policy: cross-origin
```

Or use `credentialless` instead (Chrome 96+):

```
Cross-Origin-Embedder-Policy: credentialless
```

## What Happens Without Headers

The library detects `crossOriginIsolated === false`, logs a descriptive error, and the hook returns `undefined` dimensions (the rest of your component keeps working):

```
[@crimson_dev/use-resize-observer/worker] Init failed:
Error: crossOriginIsolated is false. Worker mode requires COOP/COEP headers.
See: https://developer.mozilla.org/en-US/docs/Web/API/crossOriginIsolated
```
