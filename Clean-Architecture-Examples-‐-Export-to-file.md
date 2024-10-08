When modelling an export action, it's crucial to consider the meaning within of a context.

Export can mean different things in different contexts.

Imagine we have a React application that connects to the DHIS2 API, making DHIS2 the primary data source.

We can have two scenarios with export:

## UI utility

UI utility is when we have for example different list pages and for all of them we add export to PDF menu. Example: Imagine a new action export to PDF in all list pages in dhis2.

In this case, it is not necessary to create a new export use case because it's a UI utility like show in grid or show in list.

It's another way to render the information that replace a UI component.

Typically, we export the rows rendered in the table, and we already have the rows in a state in the custom hook.

If all the data is not present in the state, for example, because we have pagination. Typically, we use an existed use case to retrieve all data to export.

In this scenario, the presentation layer is responsible for the export action 

```TypeScript
// Custom hook
export function useDataElements() {
    const [dataElements, setDataElements] = useState<DataElement[]>();

    ...

    const export = useCallback(() => {
        // export dataElements

    },[...])

    return { export };
}
```

## Domain Action

However, it's possible that export require a specific domain action. For example, export metadata in dhis2. 

It's like a sync specific data to other system. (in this case a JSON) but the important is that is a specific use case.

Export particular data not present in any page.

This is a specific requirement and domain use case.

It's necessary to create a new use case. And if it's necessary a specific use case, the output format to save (export) the info is an implementation detail that should be modelled in a repository in the data layer.


```TypeScript
// Custom hook
export function useMetadata() {

    ...

    const exportMetadata = useCallback(() => {
        composisitonRoot.metadata.export ...

    },[...])

    return { export };
}

export class exportMetadataUseCase() {
   ...

    execute () {
       const dataElements = dataElementRepository.get ...
       const options = dataElementRepository.get ...

       externalMetadataRepository.save ({dataElements,options})
    }
}

export interface ExternalMetadataRepository() {
   save (metadata: Metadata)
}

export class ExternalMetadataJSONRepository() {
   ...

    save (metadata: Metadata) {
       //save to JSON
    }
}
```

## Summary

Remember that export can be modelled of different ways depending on the meaning.

UI utility vs Specific domain use case