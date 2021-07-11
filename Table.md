# Component - Table
This is a 'data' component and its json equivalent representation is given by the interface TableModel. Each object of this type is converted to a piece of UI during the build.

## Props:
```typescript
interface TableProps{
    edit_mode: boolean;
    page_data: Object;
    component_id: string;
}
```

## Data model:
```typescript
interface TableModel{
    title: string;
    cols: number;
    headers: string[];
    rows: string[][];
}
```