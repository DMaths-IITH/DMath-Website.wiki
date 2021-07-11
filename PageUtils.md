# Util - PageUtils.ts
This util provides various functionalities that are required to provide the editable feature of this site.

## Function getNewModel
```typescript
getNewModel: (type: string) => (InfoViewModel | ProfileViewModel | AccordionModel | BatchViewModel | ImageViewModel | CarouselModel | 
                   PublicationModel | GridViewModel | TableModel | MarqueeModel);
```
This function takes in a string and return a placeholder object of the corresponding type. It is used in the process of adding a new component in a page.

## Function getComponent
```typescript
getComponent: (component_id: string, type: string, edit_mode:boolean, context: Object) => JSX.Element
```
This function takes in the props of a 'data' component and returns an instance of the corresponding component. It is used in the process of converting the json representation of a page into its HTML counterpart.

## Function getNewId
```typescript
getNewId: () => string
```
This function generates a random and unique id each time it is invoked. It is used to assign unique ids to each component in page at the time of their creation.