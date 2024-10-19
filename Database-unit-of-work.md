# Problem
A request should create an ACID transaction, that should be committed only when the request finishes successfully. If a request fails (for whatever reason: be it 4xx or 5xx error), the transaction should rollback, effectively preventing any partial writes (e.g., insert queries that span multiple entries or tables) to persist in the database.

## Helpful links (mostly with typeorm)
- https://medium.com/@dev.muhammet.ozen/advanced-transaction-management-with-nestjs-typeorm-43a839363491
- https://stackoverflow.com/questions/77849015/how-to-use-a-transaction-across-multiple-services-in-nestjs
- https://github.com/LuanMaik/nestjs-unit-of-work
- https://github.com/LuanMaik/nestjs-typeorm-transaction-unitOfWork-AsyncLocalStorage
- https://medium.com/@rahulrulz680/unit-of-work-in-repository-pattern-b48a862d06a2

# Solution
- Setup an interceptor (`TransactionInterceptor`) that
  - creates a drizzle transaction upon each request,
  - injects the transaction instance into GraphQL context object (which is shared globally and can be used by any request-scoped provider),
  - calls the route handler,
  - rolls back the transaction if the handler throws an exception,
  - otherwise, commits the transaction.
- Make `DrizzleService` [request-scoped](https://docs.nestjs.com/fundamentals/injection-scopes), which allows it to access GraphQL context object, and consequently access the transaction instance that was created and injected by `TransactionInterceptor`.
- `DrrizleService` should then expose that transaction instance to any provider that wants to use the service.

# Side effects
- Since `DrizzleService` is request-scoped, any provider that depends on it will also be request-scoped (even if it wasn't explicitly decorated with `@Injectable({ scope: Scope.REQUEST })`) [[sauce](https://docs.nestjs.com/fundamentals/injection-scopes#scope-hierarchy)]. Also, because it's a core service that almost all resolvers/services are going to use, that means almost all resolvers/services in our app are going to be request-scoped. This will have a slight performance overhead because request-scoped providers are instantiated every time a request is made to our API and then garbage-collected when the request is finished. This is in contrast to normal providers, which are instantiated once throughout the lifetime of our Nest app. [[sauce](https://docs.nestjs.com/fundamentals/injection-scopes#performance)]
- There's another side effect that stems from the above point, which is the fact that testing now has to be done a little differently (as demonstrated by the changes in `api/src/app.resolver.spec.ts`). This is something I don't fully understand (yet), but here's the [[sauce](https://docs.nestjs.com/fundamentals/testing#testing-request-scoped-instances)] for further reading.

# TODO
- Avoid making all providers request-scoped by either:
  - using `AsyncLocalStorage` [[sauce](https://docs.nestjs.com/recipes/async-local-storage)] to store request-specific info, or
  - creating a default-scoped proxy service around `DrizzleService` that has the same API but does a little bit of magic to retrieve the correct instance of `DrizzleService`. [[sauce](https://claude.ai/chat/4fc8f204-6e72-4d10-95a2-ab3674c1b516)]