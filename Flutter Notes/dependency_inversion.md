## Analogy

Imagine you're building a house:

- **Static** = Hard-wiring a specific light bulb directly into the wall. To change it, tear down the wall.
    
- **Singleton** = Same, but with a switch. Still the same bulb forever.
    
- **Interface + DI** = A **socket**. Plug in any bulb (LED, CFL, smart bulb). Swap anytime. Test with a fake bulb.
    

---

## Simple Rule

> **Never call `new` or `getInstance()` directly in your business logic.**
> 
> Instead: Declare what you need (`IPaymentService`), let someone else provide it.

This is called **Dependency Inversion Principle** - depend on abstractions (interface), not concretions (specific class).