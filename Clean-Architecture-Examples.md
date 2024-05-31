## Import

When we are going to model an import action, it is very important to take in account the context.

This example is a situation where we have a React app connected to Dhis2 API. In this case, Dhis2 is the data source of the application.

Example:

Application to enter data values with a form.  

* New requirement:
Implement the possibility to enter bulk data values from a file.

### Bad implementation 1

This implementation creates a ImportUseCase receiving a CSV File as parameter and calling to an import method in the repository paasing the CSV File.

#### Presentation

```TypeScript
export function useUploadFile() {
    const { compositionRoot } = useAppContext();

    const [file, setFile] = useState<File | undefined>(undefined);

    const onDropFile = useCallback((file: File) => { setFile(file); },[]);

    const import = useCallback(() => {
        compositionRoot.dataValues.import(file);
    },[uploadedFile, compositionRoot.dataValues])


    return {
        file,
        onDropFile,
        import
    };
}
```

#### Domain

```TypeScript
export interface DataValueRepository {
    get(): FutureData<DataValue[]>;
    import(file: File): FutureData<void>;
}
```

```TypeScript
export class importDataValuesUseCase {
    constructor(private dataValuesRepository: DataValueRepository) {}

    async import(file: File):FutureData<void> {
        return this.dataValuesRepository.import(file);
    }
}
```

#### Data

```TypeScript

export class DataValueD2RepositoryImpl implements DataValueRepository {
    async import(file: File):FutureData<void> {
        const spreadsheet = await this.readFile(file);

        const dataValues = parseToDataValues(spreadsheet);

        return this.saveDataValues(dataValues);

    }

    ...
}
```


#### Reasons
This implementation is a bad implementation for the next reasons:
* Responsibilities:
   - Import method in the repository has a lot of responsibilities (a lot of reasons to change):
      - Knows excel: Read th CSV in a d2 repository (if in the future we change from CSV to JSON this method should change) 
      - Knows dhis2: Map between domain and dhis2 model and call to endpoints (if in the future the model or endpoint in dhis2 change this method should change) 
      - Knows enterprise business rules: if in this app for a data value the value should be > 10, the validation is done here (if in the future the enterprise business rules this method should change) 
     - Knows application business rules: if in this app only is possible to upload 100 data values in a bulk the validation is done here (if in the future the enterprise business rules this method should change) 
* The repository doesn't behave like a collection (import is not a typical collection function)
* Repository doesn't receive a domain entity (remember: repositories receive domain entities and return domain entities)
* Is not easy to change: if we have in the future to implement CSV and JSON there are no possible code to reuse, and probably we will duplicate a lot of code 
* It's not possible to create unit tests for enterprise and application business logic



### Good implementation 