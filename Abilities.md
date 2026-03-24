# AbilityModule

## OnInitialization
Called when a module is added to a modular ability 
```cs 
public abstract void OnInitialization(ModularAbilityController controller, Transform spawn, GameObject source, ModularAbility ability);
```
### Parameters

* (**ModularAbilityController** controller): The controller of this ability
* (**Transform** spawn): Where the abilities will be casted from

## Activate
Called when an ability is activated
```cs 
public abstract void Activate(bool holding);
```
bool holding: holding the use button down