## General guidelines
If not stated otherwise here, [this document](https://www.dofactory.com/reference/csharp-coding-standards) provides general set of guidelines regarding basic coding conventions in the project.

## 1. Files and Naming
1) The **methods** should be named in a descriptive fashion, according to the **no surprises** philosophy
2) There should never appear more than one consecutive empty line.
3) A single file should usually contain one class.
4) The name of the **class** should match the name of the file.
5) Simple **interfaces** can be grouped together into one file.
6) **Structs** can also be aggregated, depending on their size, into a properly named file.
7) The **using** directives should be placed at the very top of a file, above the namespace declaration.
8) An optional summary may be added above the class declaration if we feel that it is needed (the class' purpose is not obvious).
9) All **classes** should be contained in **namespace**
## 2. Regions
1) Each class that spans over ~40 lines should be divided to regions.
2) Smaller classes, e.g. containing 1-2 fields, 1-2 properties and 1-2 methods do not need to be divided to regions, as in that case it usually decreases readability.
3) The regions should come strictly in the order presented below (from top to bottom):
*  Types
*  Properties
*  Variables
*  Special Methods
*  Init Methods
*  Public Methods
*  Private Methods
4) Introducing subregions nested in the regions listed above is possible when the region will aggregate some strong correlated group of methods.
5) Introducing different regions than the ones listed above should come only with a good reason to do so.
6) The regions shouldn't be empty. (region just for the sake of it, with no code inside).
7) **Types Region**

	a) This region contains definitions of types used by that specific class.

8) **Properties Region**

	a) This region holds the properties of the class. 

	b) The properties should be used to grant public access in place of public variables, either only `Get` or both `Get` and `Set`. 

	c) The properties' names should be written in PascalCase. 

	d) **Fully private trivial properties, e.g. `private int Prop {get; set;}` should be avoided** - just use a variable instead).

9) **Variables Region**

	a) This region holds the variables and fields of the class.

	b) It is strongly advised, that variables are kept private, unless there is a very specific reason not to do so (with events being the obvious exception). 

	c) If public variables are really needed, they should be at the top of the region, after the events.
  
	d) The layout of `variables` region sections should be as follows:

	*  public const variables
	*  public readonly variables [if really needed] 
	*  public events
	*  public variables [if really needed] 
	*  internal fields [if really needed]
	*  editor fields (represented as `[SerializeField] private _SomeField`)
	*  directly injected Zenject dependencies
	*  private helper fields (caches, counters etc.) of the class  
	*  private readonly variables
	*  private const variables

	e) Each section should be spitted by an empty line.  

	f) Variable names should be written in _PascalCase, with preceeding underscore etc. (all variables should be private anyway, properties are what we should use for public access).  

	g) Attributes (e.g `[SerializeField]`, `[Inject]`) should be placed to the left of variable definition, and not above it. The exception is `[Space]` attribute, which can be placed to reflect it's behaviour in the inspector (in between variable definitions)

	h) `event` keyword should be included in every event declaration.

	i) Events shall not be hacked (defining a public method that invokes an event and can be called from outside the class) - that defeats the purpose.

	j) Events with arguments like `System.Action<T1, T2 ...>` should contain only one argument of generic type (so only `Action` and `Action<type>`). For more arguments passed in an event, a dedicated strong type should be defined, as in: `Action<StrongActionType>` with the definition `public struct StrongActionType {int value1, float value2}`

10) **Special Methods Region**

	a) This region contains all of the Unity's specific methods, such as `Awake()`, `Start()`, `Update()`, `OnDestroy()` etc.

	b) It also should contain Zenject methods like Tick(). When methods are invoked by reflection it also should be placed here.

11) **Init Methods Region**

	a) This region holds all the methods related to construction of the class, it's initialization, setup, but also it's disposal. 

	b) Methods like `SomeClass()`, `OnOpenUI()`, `IDisposable` implementation, `OnCloseUI()` etc. should go here. Public ones should be on the top, private ones should be on the bottom.

12) **Public methods Region**

	a) Implementation of interfaces should be always on top of this region. Other than that, the order does not matter that much.  

	b) If there are methods defined that are used as e.g. inspector button handlers (so they are not called explicitly from the code, but are otherwise used), use the `[UsedImplicitly]` attribute with their definition to mark that they are not dead methods (as no references to them will show on the IDE level).  

	c) When declaring methods that use the `out` keyword in their arguments, it's good to reconsider the method, as the necessity to do so usually indicates some bad method design and can be elliminated by redesigning it.

13) **Private methods Region**

	a) It is a good practice to order the private methods from top to bottom based on their order of calls in the public part of the code, but it is not super-important. 

	b) Event handlers should be placed together on the bottom of this section.

### Template of a class divided into regions:
```csharp
using System;
using UnityEngine;

namespace Template
{
    // Summary is optional
    /// <summary>
    /// Short class description stating it's purpose, 
    /// additional usage notes, warnings
    /// </summary>
    public class TemplateScript : MonoBehaviour, IDisposable
    {
        #region Types
		
        public enum   PublicEnum  {...}
        public struct PublicStruct{...}

        private struct PrivateStruct {...}	
		
        #endregion Types
		
	#region Properties
		
	public int PublicProperty { get; private set; }

        public int PublicInspectorVariable => inspectorVariable;
		
	#endregion Properties

        #region Variables
		
        public const int PUBLIC_CONST_VARIABLE = 7;

        public readonly int publicReadonlyVariable; // use property with only `get` instead

        public event Action<ConcreteType> EventHandler;
		
        public int publicVariable; // public variables really shouldn't be a thing

        internal int InternalVariable;

        [SerializeField] private int _InspectorVariable;

	[Zenject.Inject] private SomeInjectedClass      _SomeInjectedClass;
        [Zenject.Inject] private SomeOtherInjectedClass _SomeOtherInjectedClass;
		
        private int     _PrivateCounterVariable;
        private float[] _PrivateCacheVariable;

        private readonly int _PrivateReadonlyVariable;

        private const int _PRIVATE_CONST_VARIABLE = 5;

        #endregion Variables
		
	#region Special Methods
		
        private void Start() {...}

        private void OnDestroy() {...}
		
        #endregion Special Methods

	#region Init Methods
		
	public TemplateScript(){}
        
        public void Dispose(){...}
		
	#endregion Init Methods

        #region Public Methods
		
        public void PublicMethod() {...}
		 
        #endregion Public Methods
		
        #region Private Methods
		
        private void PrivateMethod() {...}
		
	private void PrivateHelperMethod() {...}
		
        #endregion Private Methods
    }
}
```
## 3. TODOs
1) If a developer wants something to be done in a future iteration of the feature (e.g. there is no assets yet to fully implement), he can place a `// TODO: do something` in code.
2) If the TODO is not intended to be fixed within the same merge request that it was placed and is a marker for some foreseeable future instead, a corresponding issue should be created on task management platform to finish the feature, describing what (and when - if applicable) it should be done. The TODOs should be then marked with an issue number (e.g. `// TODO #6aj8yu: do something`. If several TODOs can be aggregated under one issue, e.g. several TODOs related to finishing some feature, only one issue should be created with a description/subtasks of what needs finishing, and that issue number should be written in every related TODO.
3) After `TODO` phrase author should put his/her nickname so that later the next person knows who to ask in case of ambiguity.
4) `TODO: Localization` should be placed in a case when there is no localization mechanism implemented in the project yet and we are defining some temporary hard or soft-coded strings that should be localized.
5) Example TODO: `// TODO @Deusald #6aj8yu: do something`

## 4. Tests
1) Each program should have tests for each functionality.
2) Tests are named using the `[Subject]_[Action/Condition]_[ExpectedResult]` pattern, where each segment is PascalCase and segments are separated by underscores. Include only the segments relevant to the test — not all three are always required. Examples:
`PrecisionClock_Base`
`CoRoCtrl_WaitForCondition`
`Glicko_GetWinProbability_EqualPlayers_IsHalf`
`SerializableEnumCache_Read_WireValueDoesNotFitEnumStorage_ThrowsInvalidOperationException`
3) Each test should have summary comment that describe test purpose. We can state there under what condition we are testing and what is the expected results.
4) If we are testing method or property such a test must have an attribute [TestOf] where with the help of `nameof()` expression we state what is the name of testing method/property.
5) Each test should contain 3 steps:
* Arrange
* Act
* Assert

## 5. Nullables
1) If project uses nullable then some rules apply while interacting with database attributes:
- Required reference type: [BsonRequired], non-nullable, add = null!; assignment (just to avoid compilator warning)
- Required value type: [BsonRequired], nullable (otherwise it won't be validated because, it will always be assigned)
- Non-required reference type: nullable
- Non-required value type: for me depends if we care about default value. If we have an int and we are ok, that by default it will be 0 then we don’t need to make it nullable, otherwise we can make it nullable to be sure that this field wasn’t initialized.