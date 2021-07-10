# Components:
The set of components used in this project are:
- AddNew
- AdminBar
- BatchView
- Carousel
- DeleteThis
- GridView
- InfoView
- Layout
- Loader
- Marquee
- PageView
- PublicationView
- SelectView
- Swipeable
- Table
- TableView

Broadly speaking, the above components can be classified into two groups, Data components and Util components.
- The data components are those components which just receive an object and display data contained in it. Each of these components has a data model associated with it. Moreover, all these components have the same props: 
```
{
    page_data: Object;
    component_id: string;
    edit_mode: boolean;
}
```
- The util components are components that perform other tasks and in general are hard coded in their areas of use. These components include, AddNew, AdminBar, DeleteThis, Layout, Loader, PageView, SelectView and Swipeable.