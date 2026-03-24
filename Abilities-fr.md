# AbilityModule

Called when a module is added to a modular ability 
```cs 
public abstract void OnInitialization(ModularAbilityController controller, Transform spawn, GameObject source, ModularAbility ability);
```
Called when an ability is activated, holding = holding the use button down
```cs 
public abstract void Activate(bool holding);
```