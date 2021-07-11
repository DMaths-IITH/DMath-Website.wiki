# Component - TableView
This is a 'data' component and its json equivalent representation is given by the interface TableViewModel. Each object of this type is converted to a piece of UI during the build.

## Props:
```
interface TableViewProps{
    component_id: string;
    edit_mode: boolean;
    page_data: Object;
}
```

## State:
```
interface TableViewState{
    expand: Boolean;
    data: TableViewModel;
}
```

## Data models:
```
interface TableViewModel{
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