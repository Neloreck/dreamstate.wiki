#### Type
Function

#### About
Utility to get currently provided service instance. <br/>
Returns null if parameter class is not service or is not created.

#### Call Signature
```typescript
function getCurrent<T extends TContextManager>(serviceConstructor: T): InstanceType<T> | null;
```

#### Notes
  - Helps to test context services in most cases
  - Return value is optional - null if provision of requested service has not started
  - Avoid circular references
  - In most cases should be replaced by signal or query

#### Usage
For example, I want get auth manager instance and call its public method:

```typescript
const authContextManager: AuthContextManager | null = getCurrent(AuthContextManager);

if (authContextManager) {
  authContextManager.logout();
}
```
