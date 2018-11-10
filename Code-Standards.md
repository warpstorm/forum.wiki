### Namespaces
The code should be structured in namespaces which mirror the folder structure. In an effort to avoid hopelessly generic namespaces, the structure should prefer specificity over simplicity.

For example instead of creating a "helpers" folder with a couple dozen classes, I have instead organized the classes into Extensions, Filters, Middleware, and TagHelpers.

### Files and filenames
Files should contain no more than one class. File names should reflect the name of the class contained in it. In the case of server side code, such as C#, the filename should be in PascalCase. In the case of client side code or files, such as TypeScript, HTML or CSS, the filename should be in kebab-case.

For example a class named EasterEgg should be called EasterEgg.cs, or easter-egg.ts