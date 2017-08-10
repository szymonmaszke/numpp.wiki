# group `numpp_differentiation_symbolic` {#group__numpp__differentiation__symbolic}

This module provides the means for performing symbolic differentiation.

```cpp
numpp/differentiation/symbolic.hpp #includes every method in the module
numpp/differentiation/symbolic/SUBCLASS.hpp #include specific SUBCLASS
```

**Second include option SHOULDN'T be used**

Idea developed independently, but merged with the research paper [Compile Time Symbolical Differentiation 2017](https://arxiv.org/abs/1705.01729) and many ideas based on theirs. **Thank you for this paper, most of the credits belong to them! Please refer to their paper for thourough speed comparison against automatic differentiation.**

For differences mine and theirs application of the type differentiation see this paper: [numpp dissertation ](https://github.com)
 For comparison against [symengine](https://github.com/symengine/symengine), base of [SymPy](http://www.sympy.org/en/index.html) see these tests: [sympy vs numpp ](https://github.com)

**Details and usage:**

Overloads for common mathemathical operations are provided (details in classes).
Approach taken by type differentiating doesn't resemble well-known symbolic differentiation in C++, hence some examples are needed:

For convenience, in the following examples, namespace numpp::differentiation::symbolic is abbreviated as nds.

**1. Variables and constants **

Basing building blocks of the function. Can be defined as follows: 
```cpp
nds::x<0> x0{};
nds::x<1> x1{};
```

Above x variables are implicilty of type double. To express type explicitly use:

```cpp
nds::variable<int, 0> x0{};
```

Numeric parameter (of type std::size_t) differentiates every variable from the others.

```cpp
nds::constant<14> cons{};
```

Currently only integer constants are supported.

**2. Defining functions **

We only have to define Function type, there is no need to create the object.
Arithmetic operators and some other mathematical functions are overloaded for convenience in function defining.

You should use the
```cpp
using and decltype() 
```
 when defining it.

**Example of $ \sin(\cos(\frac{x_0}{x_1})*\log(x_0)) + x_2 $ creation** :

```cpp
#include"numpp/differentiation/symbolic.hpp"

using Function = decltype(sin(cos(nds::x<0>{}/nds::x<1>{})*log(nds::x<0>{})) + nds::x<2>{});
```

**3. Differentiating the function:**

There are two ways to differentiate type, as shown below:

**3.1. Predicate with_respect_to:**
```cpp
//Function as defined above
using Derivative = nds::differentiate<Function, 3>::with_respect_to<0,0,1>;
```

Above code performs 3-rd order differentiation with respect to $x_0, x_0, x_1 $ in this exact order.

**3.2. With derivative type:**
```cpp
//Function as defined above
using Derivative = Function::derivative<0>
```

Above performs differentiation with respect to $x_0$.

**4. Obtaining numerical values from expressions**

After obtaining Function type (or Derivative or similiar) you would probably like to obtain value at a given point. 
To do so, you have to create an array which size is equal to the number of independent variables
and pass it to the static constexpr function **calculate**

**Example**

```cpp
//Derivative as defined above
constexpr auto value = Derivative::calculate(std::array<double, 3>{1.,5.,7.});
```

Any object providing operator[] may be used as an argument to calculate.

**Technical Details:**

Approach of type differentiating allows this module to obtain near hand-coded efficiency for n-th order partial derivatives.

Cons - compilation may take longer as order and complexity of formula increases after this initial phase, every derivative evaluation or next differentiation will take substantially shorter amount of time than current available approaches.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public template<typename T>`  <br/>`constexpr auto `[`log`](#group__numpp__differentiation__symbolic_1ga186ca63e28a816d1cb9c8175c7839468)`(const T &)`            | 
`public template<typename T>`  <br/>`constexpr auto `[`cos`](#group__numpp__differentiation__symbolic_1gad414fd158986bf7fff7e258a6ebf182c)`(const T &)`            | 
`class `[`numpp::differentiation::symbolic::differentiate`](api-numpp_differentiation_symbolic.md#classnumpp_1_1differentiation_1_1symbolic_1_1differentiate) | Allows differentiation of N-th order.
`class `[`numpp::differentiation::symbolic::constant`](api-numpp_differentiation_symbolic.md#classnumpp_1_1differentiation_1_1symbolic_1_1constant) | Class representing constant integer number.
`class `[`numpp::differentiation::symbolic::variable`](api-numpp_differentiation_symbolic.md#classnumpp_1_1differentiation_1_1symbolic_1_1variable) | Class representing variable of any type.

## Members

#### `public template<typename T>`  <br/>`constexpr auto `[`log`](#group__numpp__differentiation__symbolic_1ga186ca63e28a816d1cb9c8175c7839468)`(const T &)` {#group__numpp__differentiation__symbolic_1ga186ca63e28a816d1cb9c8175c7839468}

#### `public template<typename T>`  <br/>`constexpr auto `[`cos`](#group__numpp__differentiation__symbolic_1gad414fd158986bf7fff7e258a6ebf182c)`(const T &)` {#group__numpp__differentiation__symbolic_1gad414fd158986bf7fff7e258a6ebf182c}

# class `numpp::differentiation::symbolic::differentiate` {#classnumpp_1_1differentiation_1_1symbolic_1_1differentiate}

Allows differentiation of N-th order.

#### Parameters
* `Function` Function which should be differentiated, see /ref numpp_differentiation_symbolic "tutorial" for more info 

#### Parameters
* `Order` order of the differentiation, e.g. 3 for 3rd order

```cpp
#include"numpp/differentiation/symbolic.hpp"
```

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `numpp::differentiation::symbolic::constant` {#classnumpp_1_1differentiation_1_1symbolic_1_1constant}

Class representing constant integer number.

#### Parameters
* `Value` integer value contained in constant object

```cpp
#include"numpp/differentiation/symbolic.hpp"
```

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `numpp::differentiation::symbolic::variable` {#classnumpp_1_1differentiation_1_1symbolic_1_1variable}

Class representing variable of any type.

#### Parameters
* `T` type of value in variable (e.g. double) 

* `Number` integer value differentiating variable from every other variable object

```cpp
#include"numpp/differentiation/symbolic.hpp"
```

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

