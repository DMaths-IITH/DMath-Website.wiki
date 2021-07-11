# Component - Accordion
This is a 'data' component and its json equivalent representation is given by the interface AccordionModel. Each object of this type is converted to a piece of UI during the build.

## Props:
```
interface AccordionProps{
    component_id: string;
    edit_mode: boolean;
    page_data: Object;
}
```

## State:
```
interface AccordionState{
    expand: Boolean;
    data: AccordionModel;
}
```

## Data models:
```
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