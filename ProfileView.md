# Component - ProfileView
This is a 'data' component and its json equivalent representation is given by the interface ProfileViewModel. Each object of this type is converted to a piece of UI during the build.

## Props:
```typescript
interface ProfileViewProps{
    edit_mode: boolean;
    page_data: Object;
    component_id: string;
}
```

## Data model:
```typescript
interface ProfileViewModel{
    Image: string;
    Name: string;
    email: string;
    Designation: string;
    Area: string;
    link: string;
    extraDetails: string[];
}
```