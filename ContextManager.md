#### Type
Abstract class.

#### About
Core abstract class for application data management. <br/>
Should be extended by application store-like managers. <br/>
Handles data separately from react rendering tree. <br/>

#### Class signature
```typescript
declare abstract class ContextManager<T extends TAnyObject, S extends TAnyObject> {

    public static get REACT_CONTEXT(): Context<T>;

    public context: T;

    public constructor(initialState?: S);

    public forceUpdate(): void;

    public setContext(next: Partial<T> | TPartialTransformer<T>): void;

    public emitSignal<D = undefined>(baseSignal: IBaseSignal<D>): void;

    public queryDataAsync<D extends any, T extends TQueryType, Q extends IOptionalQueryRequest<D, T>>(queryRequest: Q): Promise<TQueryResponse<any>>;

    public queryDataSync<D extends any, T extends TQueryType, Q extends IOptionalQueryRequest<D, T>>(queryRequest: Q): TQueryResponse<any>;

    protected onProvisionStarted(): void;

    protected onProvisionEnded(): void;

    protected beforeUpdate(nextContext: T): void;

    protected afterUpdate(previousContext: T): void;

}

```

### Getters
  - REACT_CONTEXT: Context<T>;
    - react Context getter
    - can be accessed for testing or manual consumption/provision (not desired)
    - following context is used internally when dreamstate provides or consumes data

### Fields
  - context: T;
    - generic context value
    - should be object
    - should not be updated manually - use setters or setContext method
    - same rules apply as to react component state
    - will be shallow compared with already provided one before react tree update
    - meta fields created by dreamstate utils (createActions, createNested etc) may have different checks

### Methods
  - constructor
    - has an optional parameter that can be supplied from 'Provider' initial state property

  - forceUpdate(): void;
    - forces react context update and attempts to re-render subscribed components (useManager, useContext)
    - subscribers that implement selector logic and pick only required fields will not be forced

  - setContext(next: Partial<T> | TPartialTransformer<T>): void;
    - set current context like setState for react component
    - takes partial context object, transformer function or full state snapshot as parameter
    - current context will be merged with result of transformer or parameter object
    - if context has not changed after transformation, vdom provider will not be updated and rendering will not happen

  - emitSignal(baseSignal: { type: T, data?: D }): void;
    - signal base requires type
    - signal optionally includes data field

  - queryData(queryRequest: { type: T, data?: D }): Promise<IQueryResponse | null>;
    - query includes type
    - query optionally includes data field
    - if no one responds, returns null
    - always returns promise, even if response is sync

  - queryDataSync(queryRequest: { type: T, data?: D }): IQueryResponse | null;
    - sync version of 'queryData' method
    - does not accept array of queries because JS is single threaded

  - beforeUpdate(nextContext: T): void;
    - called only before related context update
    - nextContext is a shallow copy of current with difference from setContext method

  - afterUpdate(previousContext: T): void;
    - called only after related context update
    - previousContext is a shallow copy of current with difference from setContext method

  - onProvisionStarted(): void;
    - componentDidMount alternative for services
    - called when provider is rendered by React

  - onProvisionEnded(): void;
    - componentWillUnmount alternative for services
    - called when provider is unmounting by React

#### Notes
  - Avoid constructor logic, use it for initialization
  - Context service should start working on provision start
  - Clean up everything after provision end
  - Do not modify context manually, use setContext
  - Avoid creation of deeply nested object in stores
  - Avoid setContext/forceUpdate logic in beforeUpdate/afterUpdate methods

#### Usage
For example, I need to create auth context manager that stores information about current user and provides few methods for mutations:

```typescript
export interface IAuthContext {
  authActions: {
    randomizeUser(): void;
    changeAuthenticationStatus(): void;
  };
  isAuthenticated: boolean;
  user: string;
}

export class AuthContextManager extends ContextManager<IAuthContext> {

  public readonly context: IAuthContext = {
    authActions: createActions({
      changeAuthenticationStatus: this.changeAuthenticationStatus.bind(this),
      randomizeUser: this.randomizeUser.bind(this)
    }),
    isAuthenticated: true,
    user: "anonymous"
  };

  public changeAuthenticationStatus(): void {
    this.setContext(({ isAuthenticated }) => ({ isAuthenticated: !isAuthenticated }));
  }

  public randomizeUser(): void {
    this.setContext({ user: "user-" + Math.random() });
  }

}
```

Then I would provide it with other context services.
Do not forget about scope provision.

```tsx
const ApplicationProvider = createProvider([ CustomService, AuthContextManager ]);

export function ApplicationRoot(): ReactElement {
  return (
    <ScopeProvider>
      <ApplicationProvider>
        <ApplicationRouter/>
      </ApplicationProvider>
    </ScopeProvider>
  );
}
```

For consumption I would call useManager hook:

```tsx
export function SomeNestedComponent(): ReactElement {
  const { user } = useManager(AuthContextManager);

  return (
    <div>
      Current user is: { user }
    </div>
  );
}
```
