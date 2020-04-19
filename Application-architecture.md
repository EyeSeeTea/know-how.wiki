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

- Folders are ``kebab-case``
- Files are ``PascalCase`` and except for entities include the layer section (Repository, UseCase)
- Repository implementation follow a ``{Interface}{Implementation}`` naming:
  - Domain interface: StorageRepository
  - Data implementation: StorageJSONRepository, StorageDHISRepository, etc...