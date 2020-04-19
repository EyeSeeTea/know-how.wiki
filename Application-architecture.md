# Folder and file structure

```
- src
  - data
    - {Interface}{Implementation}Repository.ts
  - domain
    - entities
      - {Entity}.ts
    - repositories
      - {Interface}Repository.ts
    - usecases
      - {Action}UseCase.ts
  - webapp
    - components
    - pages
```

Conventions:

- Folders are ``kebab-case`` and files are ``PascalCase``
- Repositories and Use cases include their type as a suffix
- Use case name is a verb and normally represents a user action (DownloadTemplateUseCase)
- Use cases only represent single actions and follow a ``Command`` pattern.
- Use case class signature is normally the following: ``constructor(...repositories).execute(...parameters)``
- Repository implementation follow a ``{Interface}{Implementation}`` naming:
  - Domain interface: StorageRepository
  - Data implementation: StorageJSONRepository, StorageDHISRepository, etc...
- Composition root is in the top level and acts as a service provider for each presentation layer.