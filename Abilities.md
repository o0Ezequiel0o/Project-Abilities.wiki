# AbilityModule
> Base class of all ability modules.
```cs
public abstract class AbilityModule
```
## Public Methods
### OnInitialization
> Called when a module is added to an ability instance. Initializes the ability module.
```cs
public abstract void OnInitialization(AbilityController controller, Transform spawn, GameObject source, Ability ability);
```
#### Parameters
* **AbilityController** controller
    * The controller of this ability.
* **Transform** spawn
    * Where the abilities will be casted from.
* **GameObject** source
    * The owner gameObject of this ability.
* **Ability** ability
    * The ability that controls the module.


***


### Activate
> Called when an ability is activated. Could be when a key is pressed or a specific action is done.
```cs
public abstract void Activate(bool holding);
```
#### Parameters
* **bool** holding
    * If it was activated by a trigger or hold action.

***

### Deactivate
> Called when an ability is deactivated. Could be by pressing a key, an action performed or when the duration finishes.
```cs
public virtual void Deactivate();
```

***

### CanActivate
> Returns if the the module can be activated.
```cs
public abstract bool CanActivate();
```

***

### CanUpgrade
> Returns if the the module can be upgraded.
```cs
public abstract bool CanUpgrade();
```

***

### Update
> Called when the ability is updated (recommended to call from monobehaviour.Update).
```cs
public virtual void Update();
```

***

### UpdateUnactive
> Called during update when the ability is unactive.
```cs
public virtual void UpdateUnactive();
```

***

### UpdateActive
> Called during update when the ability is active.
```cs
public virtual void UpdateActive();
```

***

### LateUpdate
> Called when the ability is updated after update (recommended to call from monobehaviour.LateUpdate).
```cs
public virtual void LateUpdate();
```

***

### Upgrade
> Called when the ability is upgraded. Upgrades the module.
```cs
public virtual void Upgrade();
```

***

### Destroy
> Called when the ability is Destroyed. Destroys the module.
```cs
public virtual void Destroy();
```

# IAbility