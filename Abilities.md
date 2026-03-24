# AbilityModule

## OnInitialization
Called when a module is added to an ability instance 
```cs 
public abstract void OnInitialization(AbilityController controller, Transform spawn, GameObject source, Ability ability);
```
### Parameters

* (**AbilityController** controller): The controller of this ability
* (**Transform** spawn): Where the abilities will be casted from

## Activate
Called when an ability is activated
```cs 
public abstract void Activate(bool holding);
```
bool holding: holding the use button down