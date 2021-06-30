# Folders structure in the project:

### Example and Explanation:

- Underscores are used to separate built-in Unity's and automatically generated folders by plugins from dedicated Project's ones.
- All _core project_ folders have to start with a single underscore and _Scenes_ with double underscores.
- _Plugins_, _Resources_, and _Streaming Assets_ are built-in Unity's folders, into which external scripts are automatically imported, so their names must not be changed. 
- All folder names should be written in Pascal Case style

1. __Scenes  
&nbsp;&nbsp; _(Folder for all scenes existing in the Project)_
2. _Content  
&nbsp;&nbsp; _(Folder for all artistic type of assets)_
    - Audio
        - Music
        - Sounds
    - Animations
    - Fonts
    - Materials  
    &nbsp;&nbsp; _(Materials should be separated from Models to prevent duplication of material's instances.)_
    - Models
    - Particles
    - Textures
        - Ui
3. _Data  
&nbsp;&nbsp; _(Folder for all Scriptable Object type of assets.)_
    - Presets  
    &nbsp;&nbsp; _(Scriptable objects which allow for game balance.  
    &nbsp;&nbsp; For example: the amount of health of certain creature, the durability of the element, etc. )_  
    - Settings  
    &nbsp;&nbsp; _(Scriptable objects which should be rarely tweaked after being once set.  
    &nbsp;&nbsp; For example: settings of PostProcessingStack, DynamicClouds, etc. )_
4. _Prefabs  
&nbsp;&nbsp; _(Folder for all Prefabs. Should contain folders clearly informing about the feature.)_
    - Gameplay  
    - Minigames
        - Casting
        - CableConnecting
        - Cleaning
    - Systems
        - ItemsSystem
        - JobsSystem
5. _Scripts  
&nbsp;&nbsp; _(Folder for all Scripts written for the Project. This is not a folder for external Tools/Plugins. Very similar to Prefabs)_
    - Gameplay
    - GameStates 
    - Minigames 
        - Casting
        &nbsp;&nbsp; _(If the amount of scripts in a single folder starts to grow, scripts should be moved to separate sub-folders.)_
            - Installers
            - Ui
            - Behaviors 
        - CableConnecting
        - Cleaning
    - Systems
        - ItemSystem
        - JobsSystem
6. Plugins  
&nbsp;&nbsp; _(Folder for all external Tools/Plugins. Each should have separate folder.)_  
    - I2Localization
    - MoreEffectiveCoroutines
    - DynamicClouds
    - Zenject
7. Resources  
8. StreamingAssets  