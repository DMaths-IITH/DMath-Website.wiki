# Component - Accordion
This is a 'data' component and its json equivalent representation is given by the interface AccordionModel. Each object of this type is converted to a piece of UI during the build.

## Props:
```typescript
interface AccordionProps{
    component_id: string;
    edit_mode: boolean;
    page_data: Object;
}
```

## State:
```typescript
interface AccordionState{
    expand: Boolean;
    data: AccordionModel;
}
```

## Data models:
```typescript
interface AccordionModel{
    title: string;
    content: string;
    speaker: string;
    dateVenue: string;
    links: {
        "link": string, 
        "linktext": string
    };
}
```