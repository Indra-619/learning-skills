# Clean Architecture Lite

Distilled rules for building scalable and maintainable applications using the 4-layer architecture.

## 🏗️ The 4 Layers

1. **Domain**: Core business logic, Entities, and Repository Interfaces. 
   - **Rule**: Zero external dependencies (no frameworks).
2. **Application**: Use Cases, Services, and DTOs.
   - **Rule**: Orchestrates domain objects. DTOs must be immutable.
3. **Infrastructure**: Implementation of interfaces (DB, External APIs).
   - **Rule**: Keeps technical details out of the core.
4. **API / Presentation**: Entry points (Controllers, Middleware).
   - **Rule**: Thin layer, handles HTTP/Contract mapping only.

## 🛡️ Key Guardrails

- **Dependency Direction**: Always point inward (**API → Infrastructure → Application → Domain**).
- **Rich Domain**: Avoid anemic models; put behavior in entities.
- **Independence**: Changing the database (Infra) should not affect business rules (Domain).
