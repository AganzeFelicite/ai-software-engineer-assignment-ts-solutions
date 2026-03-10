# Explanation

## What was the bug?

When `oauth2Token` was a plain object (e.g. `{ accessToken: "stale", expiresAt: 0 }`) instead of an `OAuth2Token` class instance, the `HttpClient.request()` method neither refreshed the token nor set the `Authorization` header. API requests were sent unauthenticated.

## Why did it happen?

The refresh guard in `httpClient.ts` used this condition:

```ts
if (!this.oauth2Token || (this.oauth2Token instanceof OAuth2Token && this.oauth2Token.expired))
```

A plain object is truthy, so `!this.oauth2Token` is `false`. It also fails the `instanceof OAuth2Token` check, so the second branch is `false` too. The refresh is skipped entirely. Then the header-setting code also checks `instanceof OAuth2Token`, so no `Authorization` header is added either.

## Why does your fix solve it?

The fix changes the condition to:

```ts
if (!(this.oauth2Token instanceof OAuth2Token) || this.oauth2Token.expired)
```

This refreshes the token whenever it is not a proper `OAuth2Token` instance (covering both `null` and plain objects), or when it is an instance but expired. After refresh, the token is always a real `OAuth2Token`, so the `instanceof` check for setting the header succeeds.

