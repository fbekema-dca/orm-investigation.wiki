# Dapper
- **Pros**
  - simpler to use and easier to learn for onboarding developers
  - easy to learn for existing developers
  - a lightweight library
  - low overhead of generating SQL statements improving execution performance
  - caches commonly used query statements to reduce overhead
  - more flexible mapping to multiple models
  - full control over the SQL statements
  - no change tracking

- **Cons**
  - invalid queries are identified at runtime instead of compile-time
  - more prone to SQL injection attacks if used incorrectly
  - no change tracking
  - cost to replace in existing projects
  - developers must manage transactions themselves

# Entity Framework 6
- **Pros**
  - it's what the product already supports
  - better code completion support due to entity data models
  - invalid queries are identified at compile-time instead of runtime
  - avoids most common SQL inject attacks
  - change tracking
  - supports lazy loading
  - provides caching of data
- **Cons**
  - it's deprecated and no longer being maintained
  - it's a heavyweight framework
  - overhead of creating entity models (clunky EdmGen.exe tool for autogenerate)
  - steeper learning curve
  - harder to debug when things go wrong
  - supports lazy loading

# Entity Framework Core
- **Pros**
  - better code completion support due to entity data models
  - avoids most common SQL injection attacks
  - change tracking
  - supports lazy loading
  - transparent transaction management
  - caches commonly used query statements to reduce overhead
  - provides caching of returned data
  - support for NoSQL databases (Azure Cosmo DB, MongoDB)
  - large adoption in the industry in the dotnet ecosystem (i.e. easier to hire developers with experience)
  - EF Core provides migrations for upgrading table structures
  - translates well to OData and GraphQL APIs with minimal coding required
  - quicker to migrate existing code to from EF 6

- **Cons**
  - it's a heavyweight framework
  - overhead of creating entity models (dotnet ef scaffold tool a little friendlier)
  - steeper learning curve
  - harder to debug when things go wrong
  - supports lazy loading