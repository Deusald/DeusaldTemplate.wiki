Based on: [Semantic Commit Messages](https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716)

# Commit Guidelines:

### Example:
- content(CutScenes)[#66j00w]: add new voice overs for cut scenes
- fix(Rat)[#6t30hw]: disable rat's collider after first use
- feat(TextBoard)[#84j0fs]: add dictionary for text variables in TextBoard

### Syntax:
>**type**(**scope**)[**#taksId**]: **summary**  
>**footer**

### Explanation:

#### _language_:
- always in English
- comments should be written with the use of past (preferable) or past simple
- comments have to be brief and informative

#### _type_:  
_(always lowercase, specifies the type of introduced changes)_
- feat – New feature/changed mechanic, behavior, etc. – not content itself
- fix – Fixes/restores working changed introduced by feat
- content –  New content or changes to existing, assets or their representations in engine
- refactor – Refactor with the same behavior (mostly scripts), stylistic changes in code, changed project directory structure, naming – conventions, etc.
- balance – Changes in values of parameters in existing scriptable objects, prefabs, or settings
- external – All changes in external plugins/editors/tools, etc. that are not directly in the scope of this project
- merge – Use the git default message
- docs – All changes related to project documentation, also in scripts
- version – Engine, project or tool version changed (for project tagging commit is recommended)

#### _(scope)[#taskId]_:  
- Scope in round brackets
- TaskId in square brackets
- The __scope__ defines the exact filed of the project that has been modified. For example: JobSystem, MainMenu, Player
- The __taskId__ is the id of the task in a Project Management system

#### _summary_:  
- Always starting lowercase,  
- Maximally concise, brief description of the changes, without the dot at the end  
_(best below 100 characters – keep it simple)_

#### _footer_:  
- If the project is connected to the issue tracking system you should add a link to issue/story (or epic/component/scope defined in tracking software if there is no such issue). 