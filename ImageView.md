# Component - ImageView
This is a 'data' component and its json equivalent representation is given by the interface ImageViewModel. Each object of this type is converted to a piece of UI during the build.

## Props:
```typescript
interface ImageViewProps{
    edit_mode: boolean;
    page_data: Object;
    component_id: string;
}
```

## Data model:
```typescript
interface ImageViewModel{
    image: string;
    caption: string;
}
```
