# Component - TableView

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