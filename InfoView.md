# Component - InfoView
This is a 'data' component and its json equivalent representation is given by the interface InfoViewModel. Each object of this type is converted to a piece of UI during the build.

## Props: 
```typescript
interface InfoViewProps{
    page_data: Object;
    component_id: string;
    edit_mode: boolean;
}
```

## Data Model:
```typescript
interface InfoViewModel{
    title: string;
    info: string;
    titleColor: string;
    titleAlign: "center" | "right" | "left";
    links: {
        "link":string,
        "linktext":string
    }[];
    rightFooter: string;
}
```