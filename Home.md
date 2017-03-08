Welcome to the Angular-2-best-practices wiki!
⦁	Single Responsibility
Apply the Single Responsibility Principle to all components, services, and other symbols. This helps make the app cleaner, easier to read and maintain, and more testable.
⦁	Rule of One
⦁	Do define one thing (e.g. service or component) per file.
⦁	Consider limiting files to 400 lines of code.
⦁	Why? One component per file makes it far easier to read, maintain, and avoid collisions with teams in source control.
⦁	Why? One component per file avoids hidden bugs that often arise when combining components in a file where they may share variables, create unwanted closures, or unwanted coupling with dependencies.
⦁	Why? A single component can be the default export for its file which facilitates lazy loading with the Router.
2.  Small Functions
⦁	Do define small functions.
⦁	Consider limiting to no more than 75 lines.
⦁	Naming
Naming conventions are hugely important to maintainability and readability
⦁	General Naming Guidelines
⦁	Do use consistent names for all symbols.

⦁	Do follow a pattern that describes the symbol's feature then its type. The recommended pattern is feature.type.ts.

⦁	Separate File Names with Dots and Dashes
⦁	Do use dashes to separate words in the descriptive name.
⦁	Do use dots to separate the descriptive name from the type.
⦁	Do use consistent type names for all components following a pattern that describes the component's feature then its type. A recommended pattern is feature.type.ts.
⦁	Do use conventional type names including .service, .component, .pipe, .module, .directive. Invent additional type names if you must but take care not to create too many.
⦁	Symbols and File Names
⦁	Do use consistent names for all assets named after what they represent.
⦁	Do use upper camel case for class names. Match the name of the symbol to the name of the file.
⦁	Do append the symbol name with the conventional suffix for a thing of that type (e.g., Component, Directive, Module, Pipe, Service).
⦁	Do give the filename the conventional suffix for a file of that type (e.g., .component.ts, .directive.ts, .module.ts, .pipe.ts,.service.ts).


Example-
Symbol Name	File Name
COPY CODE
@Component({ ... })
export class AppComponent { }	app.component.ts
COPY CODE
@Component({ ... })
export class HeroesComponent { }	heroes.component.ts
⦁	Service Names
⦁	Do use consistent names for all services named after their feature.
⦁	Do use upper camel case for services.
⦁	Do suffix services with Service when it is not clear what they are (e.g. when they are nouns).
Example-
Symbol Name	File Name
COPY CODE
@Injectable()
export class HeroDataService { }	hero-data.service.ts
COPY CODE
@Injectable()
export class CreditService { }	credit.service.ts
⦁	Bootstrapping
⦁	Do put bootstrapping and platform logic for the app in a file named main.ts.
⦁	Do include error handling in the bootstrapping logic.
⦁	Avoid putting app logic in the main.ts. Instead consider placing it in a component or service.
 
⦁	Directive Selectors
⦁	Do Use lower camel case for naming the selectors of directives.
⦁	Custom Prefix for Components
⦁	Do use a hyphenated, lowercase element selector value (e.g. admin-users).
⦁	Do use a custom prefix for a component selector. For example, the prefix toh represents from Tour of Heroes and the prefix admin represents an admin feature area.
⦁	Do use a prefix that identifies the feature area or the app itself.
Example-
 
 
⦁	Custom Prefix for Directives
⦁	Do use a custom prefix for the selector of directives (e.g, the prefix toh from Tour of Heroes).
⦁	Do spell non-element selectors in lower camel case unless the selector is meant to match a native HTML attribute.



Example-
 
⦁	Pipe Names
⦁	Do use consistent names for all pipes, named after their feature.



Example-
 

10.  Unit Test File Names
⦁	Do name test specification files the same as the component they test.
⦁	Do name test specification files with a suffix of .spec.
Example-
 

11.  Angular NgModule Names
⦁	Do append the symbol name with the suffix Module.
⦁	Do give the file name the .module.ts extension.
⦁	Do name the module after the feature and folder it resides in.
⦁	Do suffix a RoutingModule class name with RoutingModule.
⦁	Do end the filename of a RoutingModule with -routing.module.ts.
Example-
     
 

⦁	Coding Conventions
Have consistent set of coding, naming, and whitespace conventions.

⦁	Classes


⦁	Do use upper camel case when naming classes.

Example-

 
 
⦁	Constants
⦁	Do declare variables with const if their values should not change during the application lifetime.
⦁	Consider spelling const variables in lower camel case.
⦁	Do tolerate existing const variables that are spelled in UPPER_SNAKE_CASE.


Example-
 
⦁	Interfaces
⦁	Do name an interface using upper camel case.
⦁	Consider naming an interface without an I prefix. ( TypeScript guidelines discourage the "I" prefix.)
⦁	Consider using a class instead of an interface.






Example-
 
⦁	Properties and Methods
⦁	Do use lower camel case to name properties and methods.
⦁	Avoid prefixing private properties and methods with an underscore.



Example-
 
⦁	Import Line Spacing
⦁	Consider leaving one empty line between third party imports and application imports.
⦁	Consider listing import lines alphabetized by the module.
⦁	Consider listing destructured imported assets alphabetically.


Example-
 

 
⦁	App Structure and Angular Modules
⦁	Flat

⦁	Do keep a flat folder structure as long as possible.
⦁	Consider creating sub-folders when a folder reaches seven or more files
⦁	Overall Structural Guidelines
⦁	 Put all of the app's code in a folder named app
⦁	Consider creating a folder for a component when is has multiple accompanying files (.ts, .html, .css and .spec).
⦁	App Root Module
⦁	Do create an Angular module at the root of the application.
⦁	 Every app requires at least one Angular module.
⦁	Consider naming the root module app.module.ts.
 
⦁	Feature Modules
⦁	Do create an Angular module for all distinct features in an application (e.g. Heroes feature).
⦁	Do place the feature module in the same named folder as the feature area (.e.g app/heroes).
⦁	Do name the feature module file reflecting the name of the feature area and folder (e.g. app/heroes/heroes.module.ts)
⦁	Do name the feature module symbol reflecting the name of the feature area, folder, and file (e.g.app/heroes/heroes.module.ts defines HeroesModule).


⦁	Shared Feature Module
⦁	Do create a feature module named SharedModule in a shared folder (e.g. app/shared/shared.module.ts definesSharedModule).
⦁	Do put common components, directives and pipes that will be used throughout the application by other feature modules in the SharedModule
⦁	Core Feature Module
⦁	Do create a feature module named CoreModule in a core folder (e.g. app/core/core.module.ts defines CoreModule).
⦁	Do put a singleton service whose instance wil be shared throughout the application in the CoreModule (e.g.ExceptionService and LoggerService).
 
 
 
⦁	Prevent Reimport of Core Module
⦁	Only the root AppModule should import the CoreModule.
⦁	Do guard against reimporting of CoreModule and fail fast by adding guard logic.
 
 

⦁	Lazy Loaded Folders
⦁	A distinct application feature or workflow may be lazy loaded or loaded on demand rather than when the application starts.
⦁	Do put the contents of lazy loaded features in a lazy loaded folder. A typical lazy loaded folder contains a routing component, its child components, and their related assets and modules.

⦁	Never Directly Import Lazy Loaded Folders
⦁	Avoid allowing modules in sibling and parent folders to directly import a module in a lazy loaded feature.
⦁	Why? Directly importing and using a module will load it immediately when the intention is to load it on demand.
⦁	Components

⦁	Component Selector Naming
⦁	Do use dashed-case or kebab-case for naming the element selectors of 
Example 
@Component({
selector: 'tohHeroButton',
templateUrl: 'hero-button.component.html'
})

⦁	Components as Elements
⦁	Do define components as elements via the selector.
 
 
⦁	Extract Template and Styles to Their Own Files
⦁	Do extract templates and styles into a separate file, when more than 3 lines.
 

⦁	Decorate Input and Output Properties Inline
⦁	Do use @Input and @Output instead of the inputs and outputs properties of the @Directive and@Component` decorators:
 
⦁	Member Sequence
⦁	Do place properties up top followed by methods.
⦁	Do place private members after public members, alphabetized.
 

⦁	Put Logic in Services
⦁	Do limit logic in a component to only that required for the view. All other logic should be delegated to services.
⦁	Do move reusable logic to services and keep components simple and focused on their intended purpose.
⦁	Why? Logic in a service can more easily be isolated in a unit test, while the calling logic in the component can be easily mocked.
⦁	Don't Prefix Output Properties
⦁	Do name events without the prefix on.
⦁	Do name event handler methods with the prefix on followed by the event name.

 
 
⦁	Put Presentation Logic in the Component Class
⦁	Do put presentation logic in the component class, and not in the template.
⦁	Why? Logic will be contained in one place (the component class) instead of being spread in two places.
 
⦁	Directives
⦁	Use Directives to Enhance an Existing Element

⦁	Do use attribute directives when you have presentation logic without a template.
⦁	Why? Attributes directives don't have an associated template.
⦁	Why? An element may have more than one attribute directive applied.

 
⦁	Use HostListener and HostBinding Class Decorators
⦁	Consider preferring the @HostListener and @HostBinding to the host property of the @Directive and @Component decorators.
⦁	Do be consistent in your choice.
⦁	Why? The property associated with @HostBinding or the method associated with @HostListener can be modified only in a single place - in the directive's class. If you use the host metadata property, you must modify both the property declaration inside the controller, and the metadata associated with the directive.

 
Compare with the less preferred host metadata alternative.
⦁	Why? The host metadata is only one term to remember and doesn't require extra ES imports.

 
⦁	Services
⦁	Services are Singletons within an Injector
⦁	Do use services as singletons within the same injector. Use them for sharing data and functionality.
⦁	Why? Services are ideal for sharing methods across a feature area or an app.
⦁	Why? Services are ideal for sharing stateful in-memory data.

 
⦁	Single Responsibility
⦁	Do create services with a single responsibility that is encapsulated by its context.
⦁	Do create a new service once the service begins to exceed that singular purpose.
⦁	Why? When a service has multiple responsibilities, it becomes difficult to test.
⦁	Why? When a service has multiple responsibilities, every component or service that injects it now carries the weight of them all.

⦁	Providing a Service
⦁	Do provide services to the Angular injector at the top-most component where they will be shared.
⦁	Why? The Angular injector is hierarchical.
⦁	Why? When providing the service to a top level component, that instance is shared and available to all child components of that top level component.
⦁	Why? This is ideal when a service is sharing methods or state.
⦁	Why? This is not ideal when two different components need different instances of a service. In this scenario it would be better to provide the service at the component level that needs the new and separate instance.

 
⦁	Use the @Injectable() Class Decorator
⦁	Do use the @Injectable class decorator instead of the @Inject parameter decorator when using types as tokens for the dependencies of a service.
⦁	Why? The Angular DI mechanism resolves all dependencies of services based on their types declared with the services' constructors.
⦁	Why? When a service accepts only dependencies associated with type tokens, the @Injectable() syntax is much less verbose compared to using@Inject() on each individual constructor parameter.

 
⦁	Data Services
⦁	Separate Data Calls	
⦁	Do refactor logic for making data operations and interacting with data to a service.
⦁	Do make data services responsible for XHR calls, local storage, stashing in memory, or any other data operations.
⦁	Why? The component's responsibility is for the presentation and gathering of information for the view. It should not care how it gets the data, just that it knows who to ask for it. Separating the data services moves the logic on how to get it to the data service, and lets the component be simpler and more focused on the view.
⦁	Why? This makes it easier to test (mock or real) the data calls when testing a component that uses a data service.
⦁	Why? Data service implementation may have very specific code to handle the data repository. This may include headers, how to talk to the data, or other services such as Http. Separating the logic into a data service encapsulates this logic in a single place hiding the implementation from the outside consumers (perhaps a component), also making it easier to change the implementation.











⦁	app/shared/highlight.directive.ts













