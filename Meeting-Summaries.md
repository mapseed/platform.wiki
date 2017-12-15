## 2017-12-15

React port
- Trevor has a big PR pretty close to done, which ports over one family of components and establishes a pattern for porting future components
- Porting flavor-specific overrides is difficult
  - For flavors we don't use anymore, let's not do it up front--just leave an old version deployed, "freeze" it there, and do the update work if we ever need that flavor back again

Components vision
- Mapseed will expose lots of components which can be mixed and matched by developers to create custom map types
- Story templates: multiple pre-made configurations/layouts/themes that can be selected among by someone who doesn't know how to code
- Each flavor becomes its own repository that imports some version of Mapseed and consumes some or all of the components
- Should business logic like preparing data for the server be in components or should we put it somewhere else?
- "Tweaks" API for when developers want to make small changes to the components, like our current flavor overrides?
  - Maybe no dedicated API, just replace + compose like you would if making big changes?
  - Lifecycle hooks that define some small/reasonable number of spots that can be trivially tweaked (think callback functions)?
  - Inheritance pattern in which the map creator can override almost any method in the component?