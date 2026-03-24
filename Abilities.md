# AbilityModule
Base class of all ability modules.
```cs
public abstract class AbilityModule
```
## Public Methods
### OnInitialization
Called when a module is added to an ability instance.
```cs
public abstract void OnInitialization(AbilityController controller, Transform spawn, GameObject source, Ability ability);
```
#### Parameters

* **AbilityController** Controller
    * The controller of this ability.
* **Transform** spawn
    * Where the abilities will be casted from.
* **GameObject** source
    * The owner gameObject of this ability.
* **Ability** ability
    * The ability that controls the module.


***


### Activate
Called when an ability is activated.
```cs
public abstract void Activate(bool holding);
```
#### Parameters
* (**bool** holding:) holding the use button down.

***

### Deactivate
Called when an ability is deactivated.
```cs
public virtual void Deactivate()
```

***

### CanActivate
Returns if the the module can be activated.
```cs
public abstract bool CanActivate();
```