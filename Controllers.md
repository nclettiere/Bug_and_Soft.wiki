# Controllers

Los controllers son las clases que controlan la AI de cada NPC/Enemigo/Boss. 

Cada NPC/Enemigo/Boss hereda de la clase BaseController.cs, es decir que por ejemplo el enemigo Froggy, tiene todos los metodos y atributos del BaseController tanto como OLC y Njord. Estos tienen sus propias clases FroggyController, OLController, NjordController, doNjordControllernde se implementa codigo especifico para ese controlador.

<p>BaseController implementa las interfaces, IDamageable e IInteractable.</p>
<p>BaseController almacena los estados de cada personaje (StateMachine).</p>

***

### Lista de controladores
* [DummyController](https://github.com/nclettiere/Bug_and_Soft/blob/master/Assets/Scripts/Controllers/Characters/Dummy/DummyController.cs) : `(Neutral, Invencible)`
* [FroggyController](https://github.com/nclettiere/Bug_and_Soft/blob/master/Assets/Scripts/Controllers/Characters/Froggy/FroggyController.cs) : `(Enemy, 40HP, 10 Krone Reward) [SuperFroggy](MINIBOSS, Optional, 500HP, 100 Krone Reward)`
* [NjordController](https://github.com/nclettiere/Bug_and_Soft/blob/master/Assets/Scripts/Controllers/Characters/Njord/NjordController.cs) : `(NPC, Invencible, Interactable)`
* [OLCController](https://github.com/nclettiere/Bug_and_Soft/blob/master/Assets/Scripts/Controllers/Characters/OLC/OLC_Controller.cs) : `(BOSS, 1000HP, 120 Krone Reward)`

***

### Que metodos y atributos hereda cada clase?

- Todos los atributos con el access modifier: `public`, `protected` y/o `internal`. (los `private` solo se pueden usar dentro de BaseController)
- Todos los metodos marcados como `virtual`

Entre ellos se encuentran:
1. [private virtual void Start()](https://github.com/nclettiere/Bug_and_Soft/blob/064f9547c1cd0351e34a62a7b1feb432931b49ba/Assets/Scripts/Controllers/BaseController.cs#L115)
2. [private virtual void Update()](https://github.com/nclettiere/Bug_and_Soft/blob/064f9547c1cd0351e34a62a7b1feb432931b49ba/Assets/Scripts/Controllers/BaseController.cs#L127)
3. [private virtual void FixedUpdate()](https://github.com/nclettiere/Bug_and_Soft/blob/064f9547c1cd0351e34a62a7b1feb432931b49ba/Assets/Scripts/Controllers/BaseController.cs#L165)
4. [public virtual void Die()](https://github.com/nclettiere/Bug_and_Soft/blob/064f9547c1cd0351e34a62a7b1feb432931b49ba/Assets/Scripts/Controllers/BaseController.cs#L409)
5. [public virtual void Damage(float amount, int attackN)](https://github.com/nclettiere/Bug_and_Soft/blob/064f9547c1cd0351e34a62a7b1feb432931b49ba/Assets/Scripts/Controllers/BaseController.cs#L28)
(Parte de la interfaz [IDamageable](https://github.com/nclettiere/Bug_and_Soft/blob/master/Assets/Scripts/Controllers/Interfaces/IDamageable.cs))
6. [public virtual void Damage(DamageInfo damageInfo)](https://github.com/nclettiere/Bug_and_Soft/blob/064f9547c1cd0351e34a62a7b1feb432931b49ba/Assets/Scripts/Controllers/BaseController.cs#L34) (Parte de la interfaz [IDamageable](https://github.com/nclettiere/Bug_and_Soft/blob/master/Assets/Scripts/Controllers/Interfaces/IDamageable.cs))