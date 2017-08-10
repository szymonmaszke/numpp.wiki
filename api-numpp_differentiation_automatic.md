# group `numpp_differentiation_automatic` {#group__numpp__differentiation__automatic}

This module provides the means for performing automatic differentiation.

Only forward mode as of now, backward propagation should be provided later.

**Only first order partial differentiation supported.**

**For higher order derivatives check [Symbolic Differentiation](#group__numpp__differentiation__symbolic)**

Only arithmetic types are backed by the implementation. To specify your own type, you have to specialize is_arithmetic STL trait. Such type has to provide overload for addition and mathematical oprations like sin, cos etc. (constexpr versions for GCC compiler)

Namespace: 
```cpp
numpp::differentiation::automatic
```

Include: 
```cpp
numpp/differentiation/automatic.hpp #includes every method in the module
numpp/differentiation/automatic/SUBCLASS.hpp #include specific SUBCLASS
```

**Second include option SHOULDN'T be used**

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

