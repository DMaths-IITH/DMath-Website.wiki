# Component - GridView
This is a 'data' component and its json equivalent representation is given by the interface GridViewModel. Each object of this type is converted to a piece of UI during the build.

## Props:
```typescript
interface GridViewProps{
    page_data: Object;
    component_id: string;
    edit_mode: boolean;
    type: "GridViewTwo" | "GridViewThree";
}
```

## Data model:
```typescript
interface GridViewModel{
    items: {
        component_id: string;
        type: string;
    }[]
}
```