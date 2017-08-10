# group `numpp_differentiation_forward_automatic` {#group__numpp__differentiation__forward__automatic}

First order automatic differentiation in forward mode.

```cpp
#include"numpp/differentiation/automatic/forward.h"
```

You can use it almost in the same way as built-in arithmetic types, e.g. addition, multiplication and other similiar operations are provided.

It is advised to use auto whenever possible to ease the need of explicit namespace/class names providing.

You can use partial differentiation, but you have to specify the activity parameter in the constructor (equal to 0 for inactive node), example shown below.

/warningIf you need derivatives of higher order it is advised to use symbolic differentiation module for it's simplifying ability.

**Example: Calculating $ \frac{\partial z}{\partial x} \cos(x+y)*\sin(y) + 3 $:**
```cpp
//Active variable x with initial value of 6
numpp::differentiation::automatic::forward x{6};
//Inactive variable y with initial value of 4;
numpp::differentiation::automatic::forward y{4};
//Calculate value and partial derivative into two seperate variables
auto z = std::cos(x+y)*std::sin(y) + 3
std::cout << "Function value: " << z.value << std::endl;
std::cout << "Function derivative wrt x: " << z.derivative<< std::endl;
```

**See also**: numpp_symbolic_differentiation "Symbolic Differentiation"

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`numpp::differentiation::automatic::forward`](api-numpp_differentiation_forward_automatic.md#classnumpp_1_1differentiation_1_1automatic_1_1forward) | #### Parameters

# class `numpp::differentiation::automatic::forward` {#classnumpp_1_1differentiation_1_1automatic_1_1forward}

#### Parameters
* `T` arithmetic type contained in forward class 

You have to specialize std::is_arithmetic if you want to use type other than built-ins.

** value data member contains function value, derivative data member contains certain derivative **

```cpp
#include"numpp/differentiation/automatic/forward.h"
```

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public const T `[`value`](api-numpp_differentiation_forward_automatic.md#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a64a2339eab5772de4da0483fd5c4f895) | Contains calculated value of an expression
`public const T `[`derivative`](api-numpp_differentiation_forward_automatic.md#classnumpp_1_1differentiation_1_1automatic_1_1forward_1abcaca75164fca6c9d423d6b11b5517e9) | Contains calculated derivative of an expression
`public inline constexpr `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1ae322ba3bb0f58f80595bf463907b8312)`(T value,T derivative)` | 
`public constexpr `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1aee3aa201c624dcba4d203b667eebdc42)`(const `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward)` &) = default` | 
`public constexpr `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a6977f29fb9a93d34ccf17997a762da79)`(`[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward)` &&) = default` | 
`public constexpr `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward)` & `[`operator=`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1ae986202a11b02333dce05cead206cc4f)`(const `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward)` &) = default` | 
`public constexpr `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward)` & `[`operator=`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a082c8f6cb5faada6017dad74cc64370a)`(`[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward)` &&) = default` | 
`public inline constexpr auto `[`operator+`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a5600c62c6caba359305c2f8facbe06a0)`(const `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward)` & other)` | 
`public template<typename U,typename>`  <br/>`inline constexpr auto `[`operator+`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1ac97b21e3e666a20f4f731a65faafae79)`(U other)` | 
`public inline constexpr auto `[`operator-`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a4f7666eff1d116c6b7c3d9aefe19d69c)`(const `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward)` & other)` | 
`public template<typename U,typename>`  <br/>`inline constexpr auto `[`operator-`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1afe3627daed4fc827b0e31886ddfd5dd9)`(U other)` | 
`public template<typename U,typename>`  <br/>`inline constexpr auto `[`operator*`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a006d157f743938e11eb54668c41da769)`(U other)` | 
`public inline constexpr auto `[`operator*`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a021e057d791fb9786c0a5cd0f1c35fbe)`(const `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward)` & other)` | 
`public inline constexpr auto `[`operator/`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a1e7b473c400fcf510d8d24712821e72e)`(const `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward)` & other)` | 
`public template<typename U,typename>`  <br/>`inline constexpr auto `[`operator/`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a630cf420f7160392da3f4c575b2d8e66)`(U other)` | 

## Members

#### `public const T `[`value`](api-numpp_differentiation_forward_automatic.md#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a64a2339eab5772de4da0483fd5c4f895) {#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a64a2339eab5772de4da0483fd5c4f895}

Contains calculated value of an expression

#### `public const T `[`derivative`](api-numpp_differentiation_forward_automatic.md#classnumpp_1_1differentiation_1_1automatic_1_1forward_1abcaca75164fca6c9d423d6b11b5517e9) {#classnumpp_1_1differentiation_1_1automatic_1_1forward_1abcaca75164fca6c9d423d6b11b5517e9}

Contains calculated derivative of an expression

#### `public inline constexpr `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1ae322ba3bb0f58f80595bf463907b8312)`(T value,T derivative)` {#classnumpp_1_1differentiation_1_1automatic_1_1forward_1ae322ba3bb0f58f80595bf463907b8312}

#### `public constexpr `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1aee3aa201c624dcba4d203b667eebdc42)`(const `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward)` &) = default` {#classnumpp_1_1differentiation_1_1automatic_1_1forward_1aee3aa201c624dcba4d203b667eebdc42}

#### `public constexpr `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a6977f29fb9a93d34ccf17997a762da79)`(`[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward)` &&) = default` {#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a6977f29fb9a93d34ccf17997a762da79}

#### `public constexpr `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward)` & `[`operator=`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1ae986202a11b02333dce05cead206cc4f)`(const `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward)` &) = default` {#classnumpp_1_1differentiation_1_1automatic_1_1forward_1ae986202a11b02333dce05cead206cc4f}

#### `public constexpr `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward)` & `[`operator=`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a082c8f6cb5faada6017dad74cc64370a)`(`[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward)` &&) = default` {#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a082c8f6cb5faada6017dad74cc64370a}

#### `public inline constexpr auto `[`operator+`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a5600c62c6caba359305c2f8facbe06a0)`(const `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward)` & other)` {#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a5600c62c6caba359305c2f8facbe06a0}

#### `public template<typename U,typename>`  <br/>`inline constexpr auto `[`operator+`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1ac97b21e3e666a20f4f731a65faafae79)`(U other)` {#classnumpp_1_1differentiation_1_1automatic_1_1forward_1ac97b21e3e666a20f4f731a65faafae79}

#### `public inline constexpr auto `[`operator-`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a4f7666eff1d116c6b7c3d9aefe19d69c)`(const `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward)` & other)` {#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a4f7666eff1d116c6b7c3d9aefe19d69c}

#### `public template<typename U,typename>`  <br/>`inline constexpr auto `[`operator-`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1afe3627daed4fc827b0e31886ddfd5dd9)`(U other)` {#classnumpp_1_1differentiation_1_1automatic_1_1forward_1afe3627daed4fc827b0e31886ddfd5dd9}

#### `public template<typename U,typename>`  <br/>`inline constexpr auto `[`operator*`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a006d157f743938e11eb54668c41da769)`(U other)` {#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a006d157f743938e11eb54668c41da769}

#### `public inline constexpr auto `[`operator*`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a021e057d791fb9786c0a5cd0f1c35fbe)`(const `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward)` & other)` {#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a021e057d791fb9786c0a5cd0f1c35fbe}

#### `public inline constexpr auto `[`operator/`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a1e7b473c400fcf510d8d24712821e72e)`(const `[`forward`](#classnumpp_1_1differentiation_1_1automatic_1_1forward)` & other)` {#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a1e7b473c400fcf510d8d24712821e72e}

#### `public template<typename U,typename>`  <br/>`inline constexpr auto `[`operator/`](#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a630cf420f7160392da3f4c575b2d8e66)`(U other)` {#classnumpp_1_1differentiation_1_1automatic_1_1forward_1a630cf420f7160392da3f4c575b2d8e66}

