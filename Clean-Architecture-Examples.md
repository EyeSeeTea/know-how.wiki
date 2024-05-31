## Import

When we are going to model an import action, it is very important to take in account the context.

This example is a situation where we have a React app connected to Dhis2 API. In this case, Dhis2 is the data source of the application.

Example:

Application to enter data values with a form.  

* New requirement:
Implement the possibility to enter bulk data values from a file.


### Bad implementation 1

This implementation creates a ImportUseCase receiving a CSV File as parameter and calling to an import method in the repository passing the CSV File.

#### Presentation

```TypeScript
export function useUploadFile() {
    const { compositionRoot } = useAppContext();

    const [file, setFile] = useState<File | undefined>(undefined);

    const onDropFile = useCallback((file: File) => { setFile(file); },[]);

    const import = useCallback(() => {
        compositionRoot.dataValues.import(file).run(..., ...);;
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

    import(file: File):FutureData<void> {
        return this.dataValuesRepository.import(file);
    }
}
```

#### Data

```TypeScript

export class DataValueD2RepositoryImpl implements DataValueRepository {
    import(file: File):FutureData<void> {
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
      - Knows excel: Read the CSV in a d2 repository (if in the future we change from CSV to JSON this method should change) 
      - Knows dhis2: Map between domain and dhis2 model and call to endpoints (if in the future the model or endpoint in dhis2 change this method should change) 
      - Knows enterprise business rules: if in this app for a data value the value should be > 10, the validation is done here (if in the future the enterprise business rules this method should change) 
     - Knows application business rules: if in this app only is possible to upload 100 data values in a bulk the validation is done here (if in the future the enterprise business rules this method should change) 
* The repository doesn't behave like a collection (import is not a typical collection function)
* Repository doesn't receive a domain entity (remember: repositories receive domain entities and return domain entities)
* It's not easy to change: if we have in the future to implement CSV and JSON there are no possible code to reuse, and probably we will duplicate a lot of code 
* It's not possible to create unit tests for enterprise and application business logic



### Good implementation 

This implementation creates a ImportUseCase receiving a DataValue array as parameter and calling the save method in the repository passing the array.

#### Presentation

```TypeScript
export function useUploadFile() {
    const { compositionRoot } = useAppContext();

    const [dataValues, setDataValues] = useState<DataValue[]>([]);

    const onDropFile = useCallback((file: File) => { 
       const spreadsheet = await this.readFile(file);

       const dataValues = parseToDataValues(spreadsheet);
       
       setDataValues(dataValues); 
    },[]);

    const import = useCallback(() => {
        compositionRoot.dataValues.import(dataValues).run(..., ...);;
    },[dataValues, compositionRoot.dataValues])


    return {
        dataValues,
        onDropFile,
        import
    };
}
```

#### Domain

```TypeScript
export class DataValue extends Struct<DataValueAttrs>() {
    createNew(attrs: DataValueAttrs): DataValue {
        const value = +attrs.value;

        // Enterprise business logic
        if (isNaN(value)) {
            throw new Error("Number value is required");
        } else {
            if (value < 10){
                throw new Error("Value is too low");
            }

            return DataValue.create(attrs);
        }
    }
}
```

```TypeScript
export interface DataValueRepository {
    get(): FutureData<DataValue[]>;
    save(dataValues: DataValues): FutureData<void>;
}
```

```TypeScript
export class importDataValuesUseCase {
    constructor(private dataValuesRepository: DataValueRepository) {}

    import(dataValues: DataValues):FutureData<void> {
        // Application business logic
        if (dataValues.length > 100){
            return Future.error("Only a max of 100 data values is allowed");
        }

        return this.dataValuesRepository.import(file);
    }
}
```

#### Data

```TypeScript

export class DataValueD2RepositoryImpl implements DataValueRepository {
    async import(dataValues: DataValues):FutureData<void> {
        const d2DataValues = this.maptoD2DataValues

        return this.saveDataValues(d2DataValues);
    }
    ...
}
```


#### Reasons
This implementation is a good implementation for the next reasons:
* Responsibilities: every responsibility is separated in a different place
    - Knows excel: Custom hook is the unique place that knows about Excel and how to parse to domain entity
    - Knows dhis2: Map between domain and dhis2 model and call to endpoints 
    - Knows enterprise business rules: the domain entity contains this rules
    - Knows application business rules: use case is the unique place that knows this rules
* The repository behaves like a collection save is similar to add and the most important receive an expected a known type (domain entity)
* Repository receive a domain entity 
* It's easy to change: if we have in the future to implement CSV and JSON there are a lot of possible code to reuse, we will need to implement a new parse in the input part (custom hook)
* It's possible to create unit tests for enterprise and application business logic

## Summary

Here the key to model a good implementation is understand that the file is not the data source of the application, then a repository is not necessary to read it. It is an input mechanism to enter bulk data, equal than the form to enter a simple data. We must understand the form and the file, in this case, like an input mechanism and treat it the same way.

