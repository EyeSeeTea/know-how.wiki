### Folder and file structure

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

### Clean architecture

In this task, you should just get familiar with the architecture of the application. It uses:

-  React (bootstrapped from [create-react-app](https://reactjs.org/docs/create-a-new-react-app.html)).
-  100% [Typescript](https://www.typescriptlang.org/docs/handbook/intro.html) (use of `any` is banned).
- Functional programming (immutable objects). [article](https://medium.com/@lizfaria/intro-to-es6-and-functional-programming-in-javascript-4bf25b7b8e63)
- [Lodash](https://lodash.com/) as a utility library to work with immutable arrays/objects.
- [Material UI](https://mui.com/).
- [DHIS2](https://dhis2.org/): health management information system (HMIS), open source, web-based platform. Provides a very powerful API.
- Architecture: [Clean architecture](https://www.techtarget.com/whatis/definition/clean-architecture) to organize the code. 

#### Clean architecture

- **Domain** layer (``/src/domain``): 
   - **Entities** (``/src/domain/entities``): The objects that define the business model of the app. Entities can only use other entities, no external libraries or modules should be imported.
   - **Repositories** (``/src/domain/repositories``): Interface repositories definitions. Typical, it implements simple CRUD operations (get/list/delete/save/...) without domain logic.
   - **Use cases** (``/src/domain/usecases``): Actions performed by the presentation layer (like list users, save user, etc...).
   
- **Data** layer (``/src/data``): Concrete implementations of domain repositories. There can be multiple implementations for a given interface and the composition root decides which one is used on runtime. This code is completely detached from the presentation and can be interchanged with new/other implementations (for example, a Test repository implementation used solely for testing purposes).

- **Presentation** layer (``/src/webapp``): React components. It can only use domain entities and the composition root.

- The **composition root** (``/src/CompositionRoot.ts``) glues together use cases and data repositories. It will be called only from the presentation layer.

### Server

Test server: https://dev.eyeseetea.com/play/

User: admin
Password: district

### Hints
 
- [_Typescript]_ The usage of type `any` should be avoided.
- [_React]_ We use hooks useMemo/useCallback to keep props immutable.
- [_React_] We abstract code to custom hooks whenever possible to keep components lean.