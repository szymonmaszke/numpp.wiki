# group `numpp_roots` {#group__numpp__roots}

This module provides methods for finding roots of $f(x) = 0$.

Namespace: 
```cpp
numpp::roots
```

Include: 
```cpp
numpp/roots.h #includes every method in the module
numpp/roots/METHOD.hpp #include specific METHOD
```

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public template<typename T,typename Func,typename>`  <br/>`constexpr auto `[`bisection`](#group__numpp__roots_1ga8b5bb65b3192456c184a331f88af0b56)`(Func && f,T lower_bound,T upper_bound,std::size_t iterations)`            | 
`public template<typename T,typename Func>`  <br/>`constexpr auto `[`bisection`](#group__numpp__roots_1ga1b4f2040358e71ad1fd2bfcc8c71a8d6)`(Func && f,T && lower_bound,T && upper_bound,const double epsilon,std::size_t iterations)`            | 
`public template<typename Function,typename Derivative,typename SecondDerivative,typename T>`  <br/>`constexpr auto `[`halley`](#group__numpp__roots_1ga30924012d656a67696860b51d3d3f315)`(T && value,std::size_t iterations,const double epsilon)`            | 
`public template<typename Function,typename Derivative,typename SecondDerivative,typename T>`  <br/>`constexpr auto `[`halley`](#group__numpp__roots_1gaa5dcba977340c78cd587fc7f9a3c0648)`(T && value,Function f,Derivative df,SecondDerivative dfdf,std::size_t iterations,const double epsilon)`            | 
`public template<typename Function,typename Derivative,typename T>`  <br/>`constexpr auto `[`newton`](#group__numpp__roots_1ga756a768c79701c5506809765b24f89a0)`(T && value,std::size_t iterations,const double epsilon)`            | 
`public template<typename Function,typename Derivative,typename T>`  <br/>`constexpr auto `[`newton`](#group__numpp__roots_1ga0c3358cbe925f1840d2332f81dec42ab)`(Function && f,Derivative && df,T && value,std::size_t iterations,const double epsilon)`            | 
`public template<typename FunctionAndDerivative,typename T>`  <br/>`constexpr auto `[`newton`](#group__numpp__roots_1ga7784b72874be701ab11320a8ab594e6f)`(FunctionAndDerivative && f,T && value,std::size_t iterations,const double epsilon)`            | 

## Members

#### `public template<typename T,typename Func,typename>`  <br/>`constexpr auto `[`bisection`](#group__numpp__roots_1ga8b5bb65b3192456c184a331f88af0b56)`(Func && f,T lower_bound,T upper_bound,std::size_t iterations)` {#group__numpp__roots_1ga8b5bb65b3192456c184a331f88af0b56}

#### `public template<typename T,typename Func>`  <br/>`constexpr auto `[`bisection`](#group__numpp__roots_1ga1b4f2040358e71ad1fd2bfcc8c71a8d6)`(Func && f,T && lower_bound,T && upper_bound,const double epsilon,std::size_t iterations)` {#group__numpp__roots_1ga1b4f2040358e71ad1fd2bfcc8c71a8d6}

#### `public template<typename Function,typename Derivative,typename SecondDerivative,typename T>`  <br/>`constexpr auto `[`halley`](#group__numpp__roots_1ga30924012d656a67696860b51d3d3f315)`(T && value,std::size_t iterations,const double epsilon)` {#group__numpp__roots_1ga30924012d656a67696860b51d3d3f315}

#### `public template<typename Function,typename Derivative,typename SecondDerivative,typename T>`  <br/>`constexpr auto `[`halley`](#group__numpp__roots_1gaa5dcba977340c78cd587fc7f9a3c0648)`(T && value,Function f,Derivative df,SecondDerivative dfdf,std::size_t iterations,const double epsilon)` {#group__numpp__roots_1gaa5dcba977340c78cd587fc7f9a3c0648}

#### `public template<typename Function,typename Derivative,typename T>`  <br/>`constexpr auto `[`newton`](#group__numpp__roots_1ga756a768c79701c5506809765b24f89a0)`(T && value,std::size_t iterations,const double epsilon)` {#group__numpp__roots_1ga756a768c79701c5506809765b24f89a0}

#### `public template<typename Function,typename Derivative,typename T>`  <br/>`constexpr auto `[`newton`](#group__numpp__roots_1ga0c3358cbe925f1840d2332f81dec42ab)`(Function && f,Derivative && df,T && value,std::size_t iterations,const double epsilon)` {#group__numpp__roots_1ga0c3358cbe925f1840d2332f81dec42ab}

#### `public template<typename FunctionAndDerivative,typename T>`  <br/>`constexpr auto `[`newton`](#group__numpp__roots_1ga7784b72874be701ab11320a8ab594e6f)`(FunctionAndDerivative && f,T && value,std::size_t iterations,const double epsilon)` {#group__numpp__roots_1ga7784b72874be701ab11320a8ab594e6f}

