# Component - Carousel
This is a 'data' component and its json equivalent representation is given by the interface CarouselModel. Each object of this type is converted to a piece of UI during the build.

## Props:
```typescript
interface CarouselProps{
    edit_mode: boolean;
    page_data: Object;
    component_id: string;
}
```

## State:
```typescript
interface CarouselState{
    currentPic: number;
}
```

## Data model:
```typescript
interface CarouselModel{
    images: string[];
}
```