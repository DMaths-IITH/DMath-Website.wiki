# Component - PublicationView
This is a 'data' component and its json equivalent representation is given by the interface PublicationViewModel. Each object of this type is converted to a piece of UI during the build.

## Props:
```typescript
interface PublicationViewProps{
    page_data: Object;
    component_id: string;
    edit_mode: boolean;
}
```

## Data model:
```typescript
interface PublicationModel{
    people: string;
    name: string;
    details: string;
}
```