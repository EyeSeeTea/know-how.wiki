### Folder and file structure

```
- src
  - domain
    - entities
      - {Entity}.ts
    - repositories
      - {Interface}Repository.ts
    - usecases
      - {Action}UseCase.ts
  - data
    - {Interface}{Implementation}Repository.ts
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
  - Data implementation: StorageJSONRepository, StorageDHISRepository, and so on.
- Composition root is in the top level and acts as a service provider for each presentation layer.

### Clean architecture

- **Domain** layer (``/src/domain``): 
   - **Entities** (``/src/domain/entities``): The objects that define the business model of the app. Entities can only use other entities, no external libraries or modules should be imported.
   - **Repositories** (``/src/domain/repositories``): Interface repositories definitions. Typical, it implements simple CRUD operations (get/list/delete/save/...) without domain logic.
   - **Use cases** (``/src/domain/usecases``): Actions performed by the presentation layer (like list users, save user, etc...).
   
- **Data** layer (``/src/data``): Concrete implementations of domain repositories. There can be multiple implementations for a given interface and the composition root decides which one is used on runtime. This code is completely detached from the presentation and can be interchanged with new/other implementations (for example, a Test repository implementation used solely for testing purposes).

- **Presentation** layer (``/src/webapp``): React components. It can only use domain entities and the composition root.

- The **composition root** (``/src/CompositionRoot.ts``) glues together use cases and data repositories. It will be called only from the presentation layer.

### Examples

Here, you can view examples of Clean Architecture:
- [Import from File](https://github.com/EyeSeeTea/know-how/wiki/Clean-Architecture-Examples-%E2%80%90--Import-from-File)
- [Export to file](https://github.com/EyeSeeTea/know-how/wiki/Clean-Architecture-Examples-%E2%80%90-Export-to-file)