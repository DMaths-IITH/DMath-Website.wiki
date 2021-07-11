# Component - BatchView
This is a 'data' component and its json equivalent representation is given by the interface BatchViewModel. Each object of this type is converted to a piece of UI during the build.

## Props:
```
interface BatchViewProps{
    page_data: Object;
    component_id: string;
    edit_mode: boolean;
}
```

## Data model:
```
interface BatchViewModel{
    GrpImage: string;
    BatchName: string;
    Students: string[];
}
```