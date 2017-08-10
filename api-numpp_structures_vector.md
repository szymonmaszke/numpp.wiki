# group `numpp_structures_vector` {#group__numpp__structures__vector}

Class representing one-dimensional numerical vector.

This class provides vector with it's basic functionality. Every operations should be done in compile time.

**This implementation is obviously faster in runtime, but the compilation time may mitigate the positive effects.**Example:**
```cpp
\\Create vector
numpp::vector<double, 5> x{1,2,3,4,5}; //Implicit transposition equal to false
numpp::vector<double, 5, true> y{1,2,3,4,5}; //Transposed vector

double scalar = y*x //Returns scalar y^T * x
auto matrix = x*y //Returns matrix of x * y^T

std::cout << norm::euclidean(x) << std::endl; //prints euclidean norm of the vector
```

**If you are looking for more compile-runtime balanced implementations check Eigen, Armadillo or other libraries

```cpp
#include"numpp/structures/vector.hpp"
```
****

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public template<typename T,std::size_t Size,bool Transposition>`  <br/>`constexpr auto `[`transpose`](#group__numpp__structures__vector_1gab3289765a30dd71552bb3735d1eed2cb)`(vector< T, Size, Transposition > vec)`            | 
`public template<typename T,typename U,std::size_t Size,bool TranspositionOne,bool TranspositionTwo>`  <br/>`constexpr std::common_type_t< T, U > `[`sum`](#group__numpp__structures__vector_1ga14b45cfacf9d631e87eb16702849698b)`(const vector< T, Size, TranspositionOne > & first,const vector< U, Size, TranspositionTwo > & second)`            | 
`public template<typename T,std::size_t Size,bool Transposition>`  <br/>`constexpr T `[`sum`](#group__numpp__structures__vector_1ga433e83681dca06467aaa4960cb631c79)`(const vector< T, Size, Transposition > & vec)`            | 
`public template<typename T,std::size_t Size,bool Transposition>`  <br/>`CONSTEXPR T `[`euclidean`](#group__numpp__structures__vector_1ga0a9e277caa2ef944ec7f28a794523a19)`(const vector< T, Size, Transposition > & vec)`            | 
`public template<typename T,std::size_t Size,bool Transposition>`  <br/>`CONSTEXPR T `[`max`](#group__numpp__structures__vector_1ga4847adde1fdd241339308615285974ad)`(const vector< T, Size, Transposition > & vec)`            | 
`public template<typename T,std::size_t Size,bool Transposition>`  <br/>`CONSTEXPR T `[`taxicab`](#group__numpp__structures__vector_1ga51b9bb12dcc29ec7b36896742be8438c)`(const vector< T, Size, Transposition > & vec)`            | 
`public template<typename T,typename U,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr auto `[`operator*`](#group__numpp__structures__vector_1ga631ef12f529e5fc50704b55b8fa8b6df)`(const matrix::dense< T, Rows, Columns > & mat,const vector< U, Columns, false > & vec)`            | 
`public template<typename T,typename U,std::size_t Size,bool Transposition>`  <br/>`constexpr auto `[`operator+`](#group__numpp__structures__vector_1ga3942b8e2790d5d9b328632be6cf4aeb4)`(const vector< T, Size, Transposition > & first,const vector< U, Size, Transposition > & second)`            | 
`public template<typename T,typename U,std::size_t Size,bool Transposition>`  <br/>`constexpr auto `[`operator-`](#group__numpp__structures__vector_1gaed4254f0627625649e3db732b6ff7f76)`(const vector< T, Size, Transposition > & first,const vector< U, Size, Transposition > & second)`            | 
`public template<typename T,typename U,std::size_t Size,bool Transposition>`  <br/>`constexpr auto `[`operator*`](#group__numpp__structures__vector_1gab6aeead62bc88777e4664a8eadfa7720)`(const vector< T, Size, Transposition > & vec,U && scalar)`            | 
`public template<typename T,typename U,std::size_t Size,bool Transposition>`  <br/>`constexpr auto `[`operator*`](#group__numpp__structures__vector_1gae2786c050a7f51f3f0c9d23e2093de91)`(U scalar,const vector< T, Size, Transposition > & vec)`            | 
`public template<typename T,typename U,std::size_t Size>`  <br/>`constexpr std::common_type_t< T, U > `[`operator*`](#group__numpp__structures__vector_1ga8d85eefc2eadd9008013c43e7e90f65f)`(const vector< T, Size, true > & first,const vector< U, Size, false > & second)`            | 
`public template<typename T,typename U,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr auto `[`operator*`](#group__numpp__structures__vector_1ga79a0f32943f0dde6c938f804d132c42e)`(const vector< T, Rows, false > & first,const vector< U, Columns, true > & second)`            | 
`public template<typename T,typename U,std::size_t Size,bool Transposition>`  <br/>`constexpr auto `[`operator/`](#group__numpp__structures__vector_1ga5089883ef7a3d2a243647cb2cc543735)`(const vector< T, Size, Transposition > & vec,U scalar)`            | 
`public template<std::size_t Index,typename T,std::size_t Size,bool Transposition>`  <br/>`constexpr T & `[`get`](#group__numpp__structures__vector_1ga01dd4b7887091df5206acba15d280d48)`(`[`numpp::vector`](#classnumpp_1_1vector)`< T, Size, Transposition > & v)`            | 
`public template<std::size_t Index,typename T,std::size_t Size,bool Transposition>`  <br/>`constexpr T && `[`get`](#group__numpp__structures__vector_1ga9172642419f215f74fbfe6616c8453b2)`(`[`numpp::vector`](#classnumpp_1_1vector)`< T, Size, Transposition > && v)`            | 
`public template<std::size_t Index,typename T,std::size_t Size,bool Transposition>`  <br/>`constexpr const T & `[`get`](#group__numpp__structures__vector_1ga1a445b047ad3c94be0a15bf228bb5b5d)`(const `[`numpp::vector`](#classnumpp_1_1vector)`< T, Size, Transposition > & v)`            | 
`public template<std::size_t Index,typename T,std::size_t Size,bool Transposition>`  <br/>`constexpr const T && `[`get`](#group__numpp__structures__vector_1ga492c948b84cb987e083a913814549e8a)`(const `[`numpp::vector`](#classnumpp_1_1vector)`< T, Size, Transposition > && v)`            | 
`class `[`numpp::vector`](api-numpp_structures_vector.md#classnumpp_1_1vector) | #### Parameters
`class `[`tuple_size`](api-numpp_structures_vector.md#classtuple__size) | [tuple_size](#classtuple__size) specialization for [numpp::vector](#classnumpp_1_1vector)
`class `[`tuple_element`](api-numpp_structures_vector.md#classtuple__element) | [tuple_element](#classtuple__element) specialization for [numpp::matrix::dense](#classnumpp_1_1matrix_1_1dense)

## Members

#### `public template<typename T,std::size_t Size,bool Transposition>`  <br/>`constexpr auto `[`transpose`](#group__numpp__structures__vector_1gab3289765a30dd71552bb3735d1eed2cb)`(vector< T, Size, Transposition > vec)` {#group__numpp__structures__vector_1gab3289765a30dd71552bb3735d1eed2cb}

#### `public template<typename T,typename U,std::size_t Size,bool TranspositionOne,bool TranspositionTwo>`  <br/>`constexpr std::common_type_t< T, U > `[`sum`](#group__numpp__structures__vector_1ga14b45cfacf9d631e87eb16702849698b)`(const vector< T, Size, TranspositionOne > & first,const vector< U, Size, TranspositionTwo > & second)` {#group__numpp__structures__vector_1ga14b45cfacf9d631e87eb16702849698b}

#### `public template<typename T,std::size_t Size,bool Transposition>`  <br/>`constexpr T `[`sum`](#group__numpp__structures__vector_1ga433e83681dca06467aaa4960cb631c79)`(const vector< T, Size, Transposition > & vec)` {#group__numpp__structures__vector_1ga433e83681dca06467aaa4960cb631c79}

#### `public template<typename T,std::size_t Size,bool Transposition>`  <br/>`CONSTEXPR T `[`euclidean`](#group__numpp__structures__vector_1ga0a9e277caa2ef944ec7f28a794523a19)`(const vector< T, Size, Transposition > & vec)` {#group__numpp__structures__vector_1ga0a9e277caa2ef944ec7f28a794523a19}

#### `public template<typename T,std::size_t Size,bool Transposition>`  <br/>`CONSTEXPR T `[`max`](#group__numpp__structures__vector_1ga4847adde1fdd241339308615285974ad)`(const vector< T, Size, Transposition > & vec)` {#group__numpp__structures__vector_1ga4847adde1fdd241339308615285974ad}

#### `public template<typename T,std::size_t Size,bool Transposition>`  <br/>`CONSTEXPR T `[`taxicab`](#group__numpp__structures__vector_1ga51b9bb12dcc29ec7b36896742be8438c)`(const vector< T, Size, Transposition > & vec)` {#group__numpp__structures__vector_1ga51b9bb12dcc29ec7b36896742be8438c}

#### `public template<typename T,typename U,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr auto `[`operator*`](#group__numpp__structures__vector_1ga631ef12f529e5fc50704b55b8fa8b6df)`(const matrix::dense< T, Rows, Columns > & mat,const vector< U, Columns, false > & vec)` {#group__numpp__structures__vector_1ga631ef12f529e5fc50704b55b8fa8b6df}

#### `public template<typename T,typename U,std::size_t Size,bool Transposition>`  <br/>`constexpr auto `[`operator+`](#group__numpp__structures__vector_1ga3942b8e2790d5d9b328632be6cf4aeb4)`(const vector< T, Size, Transposition > & first,const vector< U, Size, Transposition > & second)` {#group__numpp__structures__vector_1ga3942b8e2790d5d9b328632be6cf4aeb4}

#### `public template<typename T,typename U,std::size_t Size,bool Transposition>`  <br/>`constexpr auto `[`operator-`](#group__numpp__structures__vector_1gaed4254f0627625649e3db732b6ff7f76)`(const vector< T, Size, Transposition > & first,const vector< U, Size, Transposition > & second)` {#group__numpp__structures__vector_1gaed4254f0627625649e3db732b6ff7f76}

#### `public template<typename T,typename U,std::size_t Size,bool Transposition>`  <br/>`constexpr auto `[`operator*`](#group__numpp__structures__vector_1gab6aeead62bc88777e4664a8eadfa7720)`(const vector< T, Size, Transposition > & vec,U && scalar)` {#group__numpp__structures__vector_1gab6aeead62bc88777e4664a8eadfa7720}

#### `public template<typename T,typename U,std::size_t Size,bool Transposition>`  <br/>`constexpr auto `[`operator*`](#group__numpp__structures__vector_1gae2786c050a7f51f3f0c9d23e2093de91)`(U scalar,const vector< T, Size, Transposition > & vec)` {#group__numpp__structures__vector_1gae2786c050a7f51f3f0c9d23e2093de91}

#### `public template<typename T,typename U,std::size_t Size>`  <br/>`constexpr std::common_type_t< T, U > `[`operator*`](#group__numpp__structures__vector_1ga8d85eefc2eadd9008013c43e7e90f65f)`(const vector< T, Size, true > & first,const vector< U, Size, false > & second)` {#group__numpp__structures__vector_1ga8d85eefc2eadd9008013c43e7e90f65f}

#### `public template<typename T,typename U,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr auto `[`operator*`](#group__numpp__structures__vector_1ga79a0f32943f0dde6c938f804d132c42e)`(const vector< T, Rows, false > & first,const vector< U, Columns, true > & second)` {#group__numpp__structures__vector_1ga79a0f32943f0dde6c938f804d132c42e}

#### `public template<typename T,typename U,std::size_t Size,bool Transposition>`  <br/>`constexpr auto `[`operator/`](#group__numpp__structures__vector_1ga5089883ef7a3d2a243647cb2cc543735)`(const vector< T, Size, Transposition > & vec,U scalar)` {#group__numpp__structures__vector_1ga5089883ef7a3d2a243647cb2cc543735}

#### `public template<std::size_t Index,typename T,std::size_t Size,bool Transposition>`  <br/>`constexpr T & `[`get`](#group__numpp__structures__vector_1ga01dd4b7887091df5206acba15d280d48)`(`[`numpp::vector`](#classnumpp_1_1vector)`< T, Size, Transposition > & v)` {#group__numpp__structures__vector_1ga01dd4b7887091df5206acba15d280d48}

#### `public template<std::size_t Index,typename T,std::size_t Size,bool Transposition>`  <br/>`constexpr T && `[`get`](#group__numpp__structures__vector_1ga9172642419f215f74fbfe6616c8453b2)`(`[`numpp::vector`](#classnumpp_1_1vector)`< T, Size, Transposition > && v)` {#group__numpp__structures__vector_1ga9172642419f215f74fbfe6616c8453b2}

#### `public template<std::size_t Index,typename T,std::size_t Size,bool Transposition>`  <br/>`constexpr const T & `[`get`](#group__numpp__structures__vector_1ga1a445b047ad3c94be0a15bf228bb5b5d)`(const `[`numpp::vector`](#classnumpp_1_1vector)`< T, Size, Transposition > & v)` {#group__numpp__structures__vector_1ga1a445b047ad3c94be0a15bf228bb5b5d}

#### `public template<std::size_t Index,typename T,std::size_t Size,bool Transposition>`  <br/>`constexpr const T && `[`get`](#group__numpp__structures__vector_1ga492c948b84cb987e083a913814549e8a)`(const `[`numpp::vector`](#classnumpp_1_1vector)`< T, Size, Transposition > && v)` {#group__numpp__structures__vector_1ga492c948b84cb987e083a913814549e8a}

# class `numpp::vector` {#classnumpp_1_1vector}

#### Parameters
* `T` arithmetic type contained in vector class 

* `Size` size of the vector 

* `Transposition` bool indicating whether the vector is transposed

```cpp
#include"numpp/structures/vector.hpp"
```

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::array< T, Size > `[`vector_`](api-numpp_structures_vector.md#classnumpp_1_1vector_1a470ac88412839d0a338761e13103aa38) | 
`public constexpr `[`vector`](#classnumpp_1_1vector_1aa874430bb50e9e369983e24f82d43e86)`() = default` | 
`public constexpr `[`vector`](#classnumpp_1_1vector_1ad80c07beed6f1f5e24cd5b1b59e71938)`(const `[`vector`](#classnumpp_1_1vector)` &) = default` | 
`public constexpr `[`vector`](#classnumpp_1_1vector_1aaa6ad1b5e7c8f71ff460c296486419a6)`(`[`vector`](#classnumpp_1_1vector)` &&) = default` | 
`public constexpr `[`vector`](#classnumpp_1_1vector)` & `[`operator=`](#classnumpp_1_1vector_1a2106f202b6dcf228cbd5c9c5eac519d6)`(const `[`vector`](#classnumpp_1_1vector)` &) = default` | 
`public constexpr `[`vector`](#classnumpp_1_1vector)` & `[`operator=`](#classnumpp_1_1vector_1aea654c76b157b8e826b15ef7da7bccec)`(`[`vector`](#classnumpp_1_1vector)` &&) = default` | 
`public template<typename... U,typename>`  <br/>`inline constexpr `[`vector`](#classnumpp_1_1vector_1aa56375d25f669ed670c3d04b844e8424)`(U &&... args)` | constructor acting exactly like std::initializer_list one with type checking
`public inline constexpr explicit `[`vector`](#classnumpp_1_1vector_1ac94f1a73274a498f76425a84cf6e395b)`(const `[`vector`](#classnumpp_1_1vector)`< T, Size, !Transposition > & transposed)` | copy constructor for vector with different transposition
`public inline constexpr explicit `[`vector`](#classnumpp_1_1vector_1aa1ce55da7e9a2ccf1b1624a9f5347d5e)`(`[`vector`](#classnumpp_1_1vector)`< T, Size, !Transposition > && transposed)` | move constructor for vector with different transposition
`public inline constexpr bool `[`transposed`](#classnumpp_1_1vector_1a81037f5cce7bd02354efe8b967c191bf)`() const` | 
`public inline constexpr std::size_t `[`size`](#classnumpp_1_1vector_1a1e85f0d698ea1fe89382b7f6856e2e9c)`() const` | 
`public inline constexpr std::size_t `[`max_size`](#classnumpp_1_1vector_1a43212e8baa84331d115e520883329c1e)`() const` | 
`public inline constexpr bool `[`operator==`](#classnumpp_1_1vector_1a39ba91feb3daa1156002e4e9b58e8ee9)`(const `[`vector`](#classnumpp_1_1vector)` & x) const` | 
`public inline constexpr bool `[`operator!=`](#classnumpp_1_1vector_1a79df8fa5b519885aaae962f2464c0fe6)`(const `[`vector`](#classnumpp_1_1vector)` & x) const` | 
`public inline constexpr bool `[`operator==`](#classnumpp_1_1vector_1ac4a8575eecf2826d5fd3490ca795f007)`(const `[`vector`](#classnumpp_1_1vector)`< T, Size, !Transposition > & x) const` | 
`public inline constexpr bool `[`operator!=`](#classnumpp_1_1vector_1a87f25e771d021a14b885f8b461f4bbff)`(const `[`vector`](#classnumpp_1_1vector)`< T, Size, !Transposition > & x) const` | 
`public inline constexpr reference `[`operator()`](#classnumpp_1_1vector_1a8fe38963af92e47fbc3c60f5206f46a4)`(size_type pos)` | 
`public inline constexpr const_reference `[`operator()`](#classnumpp_1_1vector_1adccd806cababde7552083fd4e6dc1120)`(size_type pos) const` | 
`public inline constexpr iterator `[`begin`](#classnumpp_1_1vector_1a4a6a323fba82f8d7e00a97e5c680f3ac)`()` | 
`public inline constexpr const_iterator `[`begin`](#classnumpp_1_1vector_1abf65526b58940a75270e79e8acb7f9de)`() const` | 
`public inline constexpr const_iterator `[`cbegin`](#classnumpp_1_1vector_1a7a50f2bcccc47bc2cbbc3a14dd4d85cd)`() const` | 
`public inline constexpr iterator `[`end`](#classnumpp_1_1vector_1a554526a327c85c0abc597dff4917b220)`()` | 
`public inline constexpr const_iterator `[`end`](#classnumpp_1_1vector_1a82561fe6ed71bea8de02702a18d3d790)`() const` | 
`public inline constexpr const_iterator `[`cend`](#classnumpp_1_1vector_1ac8aecec72fe89e6b818753a2c44ca696)`() const` | 
`public inline constexpr reverse_iterator `[`rbegin`](#classnumpp_1_1vector_1a4f7d7c70486774b877e59c072562a257)`()` | 
`public inline constexpr const_reverse_iterator `[`rbegin`](#classnumpp_1_1vector_1aaf68aef32052dbc490633fc584443e16)`() const` | 
`public inline constexpr const_reverse_iterator `[`crbegin`](#classnumpp_1_1vector_1addd32fda791bcf70bfd1b59669b56858)`() const` | 
`public inline constexpr reverse_iterator `[`rend`](#classnumpp_1_1vector_1ad25f7bea977b38be2df1a333063e4dac)`()` | 
`public inline constexpr const_reverse_iterator `[`rend`](#classnumpp_1_1vector_1aa077f06cd578ae87860a55b3d1803608)`() const` | 
`public inline constexpr const_reverse_iterator `[`crend`](#classnumpp_1_1vector_1a953588920df3adbb93c0056f98a6d5cc)`() const` | 

## Members

#### `public std::array< T, Size > `[`vector_`](api-numpp_structures_vector.md#classnumpp_1_1vector_1a470ac88412839d0a338761e13103aa38) {#classnumpp_1_1vector_1a470ac88412839d0a338761e13103aa38}

#### `public constexpr `[`vector`](#classnumpp_1_1vector_1aa874430bb50e9e369983e24f82d43e86)`() = default` {#classnumpp_1_1vector_1aa874430bb50e9e369983e24f82d43e86}

#### `public constexpr `[`vector`](#classnumpp_1_1vector_1ad80c07beed6f1f5e24cd5b1b59e71938)`(const `[`vector`](#classnumpp_1_1vector)` &) = default` {#classnumpp_1_1vector_1ad80c07beed6f1f5e24cd5b1b59e71938}

#### `public constexpr `[`vector`](#classnumpp_1_1vector_1aaa6ad1b5e7c8f71ff460c296486419a6)`(`[`vector`](#classnumpp_1_1vector)` &&) = default` {#classnumpp_1_1vector_1aaa6ad1b5e7c8f71ff460c296486419a6}

#### `public constexpr `[`vector`](#classnumpp_1_1vector)` & `[`operator=`](#classnumpp_1_1vector_1a2106f202b6dcf228cbd5c9c5eac519d6)`(const `[`vector`](#classnumpp_1_1vector)` &) = default` {#classnumpp_1_1vector_1a2106f202b6dcf228cbd5c9c5eac519d6}

#### `public constexpr `[`vector`](#classnumpp_1_1vector)` & `[`operator=`](#classnumpp_1_1vector_1aea654c76b157b8e826b15ef7da7bccec)`(`[`vector`](#classnumpp_1_1vector)` &&) = default` {#classnumpp_1_1vector_1aea654c76b157b8e826b15ef7da7bccec}

#### `public template<typename... U,typename>`  <br/>`inline constexpr `[`vector`](#classnumpp_1_1vector_1aa56375d25f669ed670c3d04b844e8424)`(U &&... args)` {#classnumpp_1_1vector_1aa56375d25f669ed670c3d04b844e8424}

constructor acting exactly like std::initializer_list one with type checking

#### `public inline constexpr explicit `[`vector`](#classnumpp_1_1vector_1ac94f1a73274a498f76425a84cf6e395b)`(const `[`vector`](#classnumpp_1_1vector)`< T, Size, !Transposition > & transposed)` {#classnumpp_1_1vector_1ac94f1a73274a498f76425a84cf6e395b}

copy constructor for vector with different transposition

Cannot be used in implict casting, you have to cast it explicitly

#### `public inline constexpr explicit `[`vector`](#classnumpp_1_1vector_1aa1ce55da7e9a2ccf1b1624a9f5347d5e)`(`[`vector`](#classnumpp_1_1vector)`< T, Size, !Transposition > && transposed)` {#classnumpp_1_1vector_1aa1ce55da7e9a2ccf1b1624a9f5347d5e}

move constructor for vector with different transposition

Cannot be used in implict casting, you have to cast it explicitly

#### `public inline constexpr bool `[`transposed`](#classnumpp_1_1vector_1a81037f5cce7bd02354efe8b967c191bf)`() const` {#classnumpp_1_1vector_1a81037f5cce7bd02354efe8b967c191bf}

#### `public inline constexpr std::size_t `[`size`](#classnumpp_1_1vector_1a1e85f0d698ea1fe89382b7f6856e2e9c)`() const` {#classnumpp_1_1vector_1a1e85f0d698ea1fe89382b7f6856e2e9c}

#### `public inline constexpr std::size_t `[`max_size`](#classnumpp_1_1vector_1a43212e8baa84331d115e520883329c1e)`() const` {#classnumpp_1_1vector_1a43212e8baa84331d115e520883329c1e}

#### `public inline constexpr bool `[`operator==`](#classnumpp_1_1vector_1a39ba91feb3daa1156002e4e9b58e8ee9)`(const `[`vector`](#classnumpp_1_1vector)` & x) const` {#classnumpp_1_1vector_1a39ba91feb3daa1156002e4e9b58e8ee9}

#### `public inline constexpr bool `[`operator!=`](#classnumpp_1_1vector_1a79df8fa5b519885aaae962f2464c0fe6)`(const `[`vector`](#classnumpp_1_1vector)` & x) const` {#classnumpp_1_1vector_1a79df8fa5b519885aaae962f2464c0fe6}

#### `public inline constexpr bool `[`operator==`](#classnumpp_1_1vector_1ac4a8575eecf2826d5fd3490ca795f007)`(const `[`vector`](#classnumpp_1_1vector)`< T, Size, !Transposition > & x) const` {#classnumpp_1_1vector_1ac4a8575eecf2826d5fd3490ca795f007}

#### `public inline constexpr bool `[`operator!=`](#classnumpp_1_1vector_1a87f25e771d021a14b885f8b461f4bbff)`(const `[`vector`](#classnumpp_1_1vector)`< T, Size, !Transposition > & x) const` {#classnumpp_1_1vector_1a87f25e771d021a14b885f8b461f4bbff}

#### `public inline constexpr reference `[`operator()`](#classnumpp_1_1vector_1a8fe38963af92e47fbc3c60f5206f46a4)`(size_type pos)` {#classnumpp_1_1vector_1a8fe38963af92e47fbc3c60f5206f46a4}

#### `public inline constexpr const_reference `[`operator()`](#classnumpp_1_1vector_1adccd806cababde7552083fd4e6dc1120)`(size_type pos) const` {#classnumpp_1_1vector_1adccd806cababde7552083fd4e6dc1120}

#### `public inline constexpr iterator `[`begin`](#classnumpp_1_1vector_1a4a6a323fba82f8d7e00a97e5c680f3ac)`()` {#classnumpp_1_1vector_1a4a6a323fba82f8d7e00a97e5c680f3ac}

#### `public inline constexpr const_iterator `[`begin`](#classnumpp_1_1vector_1abf65526b58940a75270e79e8acb7f9de)`() const` {#classnumpp_1_1vector_1abf65526b58940a75270e79e8acb7f9de}

#### `public inline constexpr const_iterator `[`cbegin`](#classnumpp_1_1vector_1a7a50f2bcccc47bc2cbbc3a14dd4d85cd)`() const` {#classnumpp_1_1vector_1a7a50f2bcccc47bc2cbbc3a14dd4d85cd}

#### `public inline constexpr iterator `[`end`](#classnumpp_1_1vector_1a554526a327c85c0abc597dff4917b220)`()` {#classnumpp_1_1vector_1a554526a327c85c0abc597dff4917b220}

#### `public inline constexpr const_iterator `[`end`](#classnumpp_1_1vector_1a82561fe6ed71bea8de02702a18d3d790)`() const` {#classnumpp_1_1vector_1a82561fe6ed71bea8de02702a18d3d790}

#### `public inline constexpr const_iterator `[`cend`](#classnumpp_1_1vector_1ac8aecec72fe89e6b818753a2c44ca696)`() const` {#classnumpp_1_1vector_1ac8aecec72fe89e6b818753a2c44ca696}

#### `public inline constexpr reverse_iterator `[`rbegin`](#classnumpp_1_1vector_1a4f7d7c70486774b877e59c072562a257)`()` {#classnumpp_1_1vector_1a4f7d7c70486774b877e59c072562a257}

#### `public inline constexpr const_reverse_iterator `[`rbegin`](#classnumpp_1_1vector_1aaf68aef32052dbc490633fc584443e16)`() const` {#classnumpp_1_1vector_1aaf68aef32052dbc490633fc584443e16}

#### `public inline constexpr const_reverse_iterator `[`crbegin`](#classnumpp_1_1vector_1addd32fda791bcf70bfd1b59669b56858)`() const` {#classnumpp_1_1vector_1addd32fda791bcf70bfd1b59669b56858}

#### `public inline constexpr reverse_iterator `[`rend`](#classnumpp_1_1vector_1ad25f7bea977b38be2df1a333063e4dac)`()` {#classnumpp_1_1vector_1ad25f7bea977b38be2df1a333063e4dac}

#### `public inline constexpr const_reverse_iterator `[`rend`](#classnumpp_1_1vector_1aa077f06cd578ae87860a55b3d1803608)`() const` {#classnumpp_1_1vector_1aa077f06cd578ae87860a55b3d1803608}

#### `public inline constexpr const_reverse_iterator `[`crend`](#classnumpp_1_1vector_1a953588920df3adbb93c0056f98a6d5cc)`() const` {#classnumpp_1_1vector_1a953588920df3adbb93c0056f98a6d5cc}

# class `tuple_size` {#classtuple__size}

[tuple_size](#classtuple__size) specialization for [numpp::vector](#classnumpp_1_1vector)

#### Parameters
* `T` arithmetic type contained in vector class 

* `Size` size of the vector 

* `Transposition` bool indicating whether the vector is transposed

Check C++ standard library for information about this structure.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `tuple_element` {#classtuple__element}

[tuple_element](#classtuple__element) specialization for [numpp::matrix::dense](#classnumpp_1_1matrix_1_1dense)

#### Parameters
* `Index` Index inside the vector container, specifying concrete element 

* `T` arithmetic type contained in matrix class 

* `Rows` number of matrix rows 

* `Columns` number of matrix columns

Check C++ standard library for information about this structure.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

