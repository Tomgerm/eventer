# Angular Project – Architecture Guidelines

## Design Principles
- **S** – Each service, component, and class has ONE responsibility. 
  Split when a class handles both logic and UI concerns.
- **O** – Use interfaces and abstract classes to extend behavior. 
  Never modify existing, tested services — extend them.
- **L** – Subclasses/implementations must be substitutable for their base type.
  Avoid overriding methods in ways that break parent contracts.
- **I** – Prefer small, focused interfaces. Never force a class to implement 
  methods it doesn't use.
- **D** – Depend on abstractions (interfaces/tokens), not concrete classes.
  Use Angular's DI system with InjectionTokens for all dependencies.

## Angular-specific conventions
- Services: one concern per service (e.g., `AuthService` ≠ `UserProfileService`)
- Components: only handle display logic, delegate business logic to services
- Use `InjectionToken` for swappable implementations (DIP)
- Prefer `OnPush` change detection for performance and purity
