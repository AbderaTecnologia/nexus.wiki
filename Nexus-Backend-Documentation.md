# Nexus Backend Documentation

## Project Overview
Nexus is a modular backend system built with .NET 9.0, following clean architecture principles and domain-driven design (DDD). The system is containerized using Docker and uses PostgreSQL as its database.

## Architecture

### Project Structure
```plaintext
/backend
├── core/                  # Core shared libraries
│   ├── Nexus.Core.Api
│   ├── Nexus.Core.Application
│   ├── Nexus.Core.Domain
│   ├── Nexus.Core.Extensions
│   └── Nexus.Core.Infra
├── modules/               # Business modules
│   ├── Nexus.Auth        # Authentication module
│   ├── Nexus.Cadastro    # Registration module
│   ├── Nexus.Financeiro  # Financial module
│   ├── Nexus.Folha       # Payroll module
│   ├── Nexus.NotaFiscal  # Invoice module
│   └── Nexus.Tarefas     # Tasks module
└── dockerfiles/          # Docker configuration files
```

### Module Structure
Each module follows a similar structure:
```plaintext
Module.Name/
├── src/
│   ├── Module.Name.Api         # API Controllers and configurations
│   ├── Module.Name.Application # Use cases and application logic
│   ├── Module.Name.Domain      # Domain entities and business rules
│   └── Module.Name.Infra       # Infrastructure implementations
```

## Key Technologies

- **Framework**: .NET 9.0
- **Database**: PostgreSQL
- **Authentication**: JWT Bearer
- **API Documentation**: APIWeaver.OpenApi
- **Dependency Injection**: Native .NET DI
- **ORM**: Entity Framework Core
- **Messaging**: MediatR
- **Validation**: FluentValidation

## Development Guidelines

### Creating a New Module

1. Follow the existing module structure
2. Implement the required interfaces from Core
3. Register dependencies in the module's `RepositoriesInstallerExtensions.cs`
4. Add migration scripts if database changes are needed

### Database Migrations

Use the provided scripts to manage database migrations:

```bash
./create-migration.sh "MigrationName"
```

To apply migrations:
```bash
./update-database.sh
```

### Docker Support

Each module can be containerized using the provided Dockerfile templates in the `dockerfiles` directory. Example:

```bash
docker build -f dockerfiles/Module.Api.dockerfile .
```

## Core Concepts

### Entity Framework Configuration
- All database contexts inherit from <mcfile name="ApplicationDbContext.cs" path="/Users/alexrochaf/repos/abdera/nexus/backend/core/Nexus.Core.Infra/Persistence/ApplicationDbContext.cs"></mcfile>
- Each module maintains its own migrations
- Multi-tenancy is handled through the `CompanyId` filter

### Repository Pattern
- Repositories are defined in each module's Infra layer
- Example implementation can be found in <mcfile name="FuncionarioRepository.cs" path="/Users/alexrochaf/repos/abdera/nexus/backend/modules/Nexus.Folha/src/Nexus.Folha.Infra/Repositories/FuncionarioRepository.cs"></mcfile>

### Authentication
- Centralized in the Auth module
- Uses JWT tokens for authentication
- User management and company association

## Best Practices

1. **Dependency Injection**
   - Register services in the module's `RepositoriesInstallerExtensions.cs`
   - Use interface segregation
   - Prefer scoped lifetime for database contexts

2. **Error Handling**
   - Use try-catch blocks in repositories
   - Log errors appropriately
   - Return null for repository errors to handle at service level

3. **Code Organization**
   - Keep modules independent
   - Share common code through the Core project
   - Follow the established folder structure

4. **Testing**
   - Write unit tests for business logic
   - Use `[ExcludeFromCodeCoverage]` for infrastructure code
   - Mock external dependencies

## Getting Started

1. Clone the repository
2. Install .NET 9.0 SDK
3. Run database migrations
4. Start required modules using Docker Compose or directly through Visual Studio/dotnet CLI

## Contribution Guidelines

1. Create feature branches from `main`
2. Follow the existing code style
3. Include appropriate tests
4. Update documentation when adding new features
5. Submit pull requests for review

This documentation provides a basic understanding of the project structure and guidelines. For specific implementation details, refer to the individual module documentation and code examples.