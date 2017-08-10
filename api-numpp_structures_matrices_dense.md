# group `numpp_structures_matrices_dense` {#group__numpp__structures__matrices__dense}

Module containg constexpr dense matrix implementation.

**Compilation time of this matrix may mitigate any runtime speedup.
For dissertation of the problem see /ref praca 

This matrix implementation uses heavy TMP tricks and C++17 functionality is required in order for it to work.**

****If you are looking for more compile-runtime balanced implementations check Eigen, Armadillo or other libraries

**Example:**
```cpp
//Declaration of matrix
numpp::matrix::dense<double, 3, 3> mat{
                                              0,  2,   3.15
                                              4,  8,   12,
                                              5., 7.7, 4.2
                                              };
//Perform matrix multiplication
//Other operations have operator overloaded as well
auto new = mat*mat;
//Operation against scalar
auto divided = mat/3.14;

auto transposed = transpose(mat);

//Uses iterators, so you can print it this way:
for(const auto& row: mat){
  for(const auto& elem: row)
    std::cout << elem << " ";
  std::cout << std::endl;
}
```
****

****
```cpp
#include"numpp/structures/matrices/dense"
```
****

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public template<typename T,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr dense< T, Columns, Rows > `[`transpose`](#group__numpp__structures__matrices__dense_1ga07f80d900be174247ad3a3c42e9244fd)`(const dense< T, Rows, Columns > & matrix)`            | 
`public template<typename T,typename U,std::size_t Rows,std::size_t Columns>`  <br/>`CONSTEXPR `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > `[`pow`](#group__numpp__structures__matrices__dense_1ga60cc656d6425b919b2876e520854d029)`(const `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > & matrix,U && exp)`            | 
`public template<typename T,std::size_t Rows,std::size_t Columns>`  <br/>`CONSTEXPR `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > `[`log`](#group__numpp__structures__matrices__dense_1gaad33179f3c1ba4df7469b7e3b0da7dbf)`(const `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > & matrix)`            | 
`public template<typename T,std::size_t Rows,std::size_t Columns>`  <br/>`CONSTEXPR `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > `[`exp`](#group__numpp__structures__matrices__dense_1ga5455e1c6ea8020055f4873c6c07d5810)`(const `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > & matrix)`            | 
`public template<typename T,std::size_t Rows,std::size_t Columns>`  <br/>`CONSTEXPR `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > `[`abs`](#group__numpp__structures__matrices__dense_1gaa1377585547eae134c6ce13018e08a6b)`(const `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > & matrix)`            | 
`public template<typename T,std::size_t Rows,std::size_t Columns>`  <br/>`CONSTEXPR `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > `[`sqrt`](#group__numpp__structures__matrices__dense_1gac89face89afdd17bfd0c07fda3997db2)`(const `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > & matrix)`            | 
`public template<typename T,std::size_t Rows,std::size_t Columns>`  <br/>`CONSTEXPR `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > `[`sin`](#group__numpp__structures__matrices__dense_1ga3cccd3987b35936ecd0368f9dc4d6832)`(const `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > & matrix)`            | 
`public template<typename T,std::size_t Rows,std::size_t Columns>`  <br/>`CONSTEXPR `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > `[`cos`](#group__numpp__structures__matrices__dense_1gaf4c3368b8cb2cdb05c0dd5a4d1790480)`(const `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > & matrix)`            | 
`public template<typename T,typename U,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr auto `[`operator+`](#group__numpp__structures__matrices__dense_1ga9fdd727151e15fa8f6a806b9828d06d4)`(const dense< T, Rows, Columns > & first,const dense< U, Rows, Columns > & second)`            | 
`public template<typename T,typename U,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr auto `[`operator-`](#group__numpp__structures__matrices__dense_1ga1a99075b6985b2ccafb41a6d9ad91824)`(const dense< T, Rows, Columns > & first,const dense< U, Rows, Columns > & second)`            | 
`public template<typename T,typename U,std::size_t RowsColumns,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr auto `[`operator*`](#group__numpp__structures__matrices__dense_1ga9f59a9112db4704ed081eaf0c2b738b5)`(const dense< U, Rows, RowsColumns > & first,const dense< T, RowsColumns, Columns > & second)`            | 
`public template<typename T,typename U,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr auto `[`multiply`](#group__numpp__structures__matrices__dense_1gaeaace68ab41170931eb69e1cdb4fa381)`(const dense< T, Rows, Columns > & first,const dense< U, Rows, Columns > & second)`            | 
`public template<typename T,typename U,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr auto `[`operator*`](#group__numpp__structures__matrices__dense_1ga4ba3829a99216c5210cd95f49b703cf0)`(const dense< T, Rows, Columns > & matrix,const U scalar)`            | 
`public template<typename T,typename U,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr auto `[`operator*`](#group__numpp__structures__matrices__dense_1ga6eabf8b5b95a1aeea6b7dc2e4344619e)`(const U scalar,const dense< T, Rows, Columns > & matrix)`            | 
`public template<typename T,typename U,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr auto `[`operator/`](#group__numpp__structures__matrices__dense_1ga47bac473f5d6fe8ca8e085f8897d3f81)`(const dense< T, Rows, Columns > & matrix,const U scalar)`            | 
`public template<typename T,typename U,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr auto `[`operator/`](#group__numpp__structures__matrices__dense_1ga1a70f81ac03f3832f97467af1dd782fc)`(const dense< T, Rows, Columns > & first,const dense< U, Rows, Columns > & second)`            | 
`public template<std::size_t Index,typename T,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr T & `[`get`](#group__numpp__structures__matrices__dense_1gaa9d630e00d9adfc653c428dad39d1b56)`(dense< T, Rows, Columns > & n)`            | 
`public template<std::size_t Index,typename T,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr T & `[`get`](#group__numpp__structures__matrices__dense_1ga161ec12506af265f6c407b695b06974c)`(dense< T, Rows, Columns > && n)`            | 
`public template<std::size_t Index,typename T,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr const T & `[`get`](#group__numpp__structures__matrices__dense_1ga5587c6c4095d1147e35da4860e22df52)`(const dense< T, Rows, Columns > & n)`            | 
`public template<std::size_t Index,typename T,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr const T && `[`get`](#group__numpp__structures__matrices__dense_1ga8a016cefdf00f72d041d313318e7a2fc)`(const dense< T, Rows, Columns > && n)`            | 
`class `[`numpp::matrix::dense`](api-numpp_structures_matrices_dense.md#classnumpp_1_1matrix_1_1dense) | #### Parameters

## Members

#### `public template<typename T,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr dense< T, Columns, Rows > `[`transpose`](#group__numpp__structures__matrices__dense_1ga07f80d900be174247ad3a3c42e9244fd)`(const dense< T, Rows, Columns > & matrix)` {#group__numpp__structures__matrices__dense_1ga07f80d900be174247ad3a3c42e9244fd}

#### `public template<typename T,typename U,std::size_t Rows,std::size_t Columns>`  <br/>`CONSTEXPR `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > `[`pow`](#group__numpp__structures__matrices__dense_1ga60cc656d6425b919b2876e520854d029)`(const `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > & matrix,U && exp)` {#group__numpp__structures__matrices__dense_1ga60cc656d6425b919b2876e520854d029}

#### `public template<typename T,std::size_t Rows,std::size_t Columns>`  <br/>`CONSTEXPR `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > `[`log`](#group__numpp__structures__matrices__dense_1gaad33179f3c1ba4df7469b7e3b0da7dbf)`(const `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > & matrix)` {#group__numpp__structures__matrices__dense_1gaad33179f3c1ba4df7469b7e3b0da7dbf}

#### `public template<typename T,std::size_t Rows,std::size_t Columns>`  <br/>`CONSTEXPR `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > `[`exp`](#group__numpp__structures__matrices__dense_1ga5455e1c6ea8020055f4873c6c07d5810)`(const `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > & matrix)` {#group__numpp__structures__matrices__dense_1ga5455e1c6ea8020055f4873c6c07d5810}

#### `public template<typename T,std::size_t Rows,std::size_t Columns>`  <br/>`CONSTEXPR `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > `[`abs`](#group__numpp__structures__matrices__dense_1gaa1377585547eae134c6ce13018e08a6b)`(const `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > & matrix)` {#group__numpp__structures__matrices__dense_1gaa1377585547eae134c6ce13018e08a6b}

#### `public template<typename T,std::size_t Rows,std::size_t Columns>`  <br/>`CONSTEXPR `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > `[`sqrt`](#group__numpp__structures__matrices__dense_1gac89face89afdd17bfd0c07fda3997db2)`(const `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > & matrix)` {#group__numpp__structures__matrices__dense_1gac89face89afdd17bfd0c07fda3997db2}

#### `public template<typename T,std::size_t Rows,std::size_t Columns>`  <br/>`CONSTEXPR `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > `[`sin`](#group__numpp__structures__matrices__dense_1ga3cccd3987b35936ecd0368f9dc4d6832)`(const `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > & matrix)` {#group__numpp__structures__matrices__dense_1ga3cccd3987b35936ecd0368f9dc4d6832}

#### `public template<typename T,std::size_t Rows,std::size_t Columns>`  <br/>`CONSTEXPR `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > `[`cos`](#group__numpp__structures__matrices__dense_1gaf4c3368b8cb2cdb05c0dd5a4d1790480)`(const `[`numpp::matrix::dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > & matrix)` {#group__numpp__structures__matrices__dense_1gaf4c3368b8cb2cdb05c0dd5a4d1790480}

#### `public template<typename T,typename U,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr auto `[`operator+`](#group__numpp__structures__matrices__dense_1ga9fdd727151e15fa8f6a806b9828d06d4)`(const dense< T, Rows, Columns > & first,const dense< U, Rows, Columns > & second)` {#group__numpp__structures__matrices__dense_1ga9fdd727151e15fa8f6a806b9828d06d4}

#### `public template<typename T,typename U,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr auto `[`operator-`](#group__numpp__structures__matrices__dense_1ga1a99075b6985b2ccafb41a6d9ad91824)`(const dense< T, Rows, Columns > & first,const dense< U, Rows, Columns > & second)` {#group__numpp__structures__matrices__dense_1ga1a99075b6985b2ccafb41a6d9ad91824}

#### `public template<typename T,typename U,std::size_t RowsColumns,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr auto `[`operator*`](#group__numpp__structures__matrices__dense_1ga9f59a9112db4704ed081eaf0c2b738b5)`(const dense< U, Rows, RowsColumns > & first,const dense< T, RowsColumns, Columns > & second)` {#group__numpp__structures__matrices__dense_1ga9f59a9112db4704ed081eaf0c2b738b5}

#### `public template<typename T,typename U,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr auto `[`multiply`](#group__numpp__structures__matrices__dense_1gaeaace68ab41170931eb69e1cdb4fa381)`(const dense< T, Rows, Columns > & first,const dense< U, Rows, Columns > & second)` {#group__numpp__structures__matrices__dense_1gaeaace68ab41170931eb69e1cdb4fa381}

#### `public template<typename T,typename U,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr auto `[`operator*`](#group__numpp__structures__matrices__dense_1ga4ba3829a99216c5210cd95f49b703cf0)`(const dense< T, Rows, Columns > & matrix,const U scalar)` {#group__numpp__structures__matrices__dense_1ga4ba3829a99216c5210cd95f49b703cf0}

#### `public template<typename T,typename U,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr auto `[`operator*`](#group__numpp__structures__matrices__dense_1ga6eabf8b5b95a1aeea6b7dc2e4344619e)`(const U scalar,const dense< T, Rows, Columns > & matrix)` {#group__numpp__structures__matrices__dense_1ga6eabf8b5b95a1aeea6b7dc2e4344619e}

#### `public template<typename T,typename U,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr auto `[`operator/`](#group__numpp__structures__matrices__dense_1ga47bac473f5d6fe8ca8e085f8897d3f81)`(const dense< T, Rows, Columns > & matrix,const U scalar)` {#group__numpp__structures__matrices__dense_1ga47bac473f5d6fe8ca8e085f8897d3f81}

#### `public template<typename T,typename U,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr auto `[`operator/`](#group__numpp__structures__matrices__dense_1ga1a70f81ac03f3832f97467af1dd782fc)`(const dense< T, Rows, Columns > & first,const dense< U, Rows, Columns > & second)` {#group__numpp__structures__matrices__dense_1ga1a70f81ac03f3832f97467af1dd782fc}

#### `public template<std::size_t Index,typename T,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr T & `[`get`](#group__numpp__structures__matrices__dense_1gaa9d630e00d9adfc653c428dad39d1b56)`(dense< T, Rows, Columns > & n)` {#group__numpp__structures__matrices__dense_1gaa9d630e00d9adfc653c428dad39d1b56}

#### `public template<std::size_t Index,typename T,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr T & `[`get`](#group__numpp__structures__matrices__dense_1ga161ec12506af265f6c407b695b06974c)`(dense< T, Rows, Columns > && n)` {#group__numpp__structures__matrices__dense_1ga161ec12506af265f6c407b695b06974c}

#### `public template<std::size_t Index,typename T,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr const T & `[`get`](#group__numpp__structures__matrices__dense_1ga5587c6c4095d1147e35da4860e22df52)`(const dense< T, Rows, Columns > & n)` {#group__numpp__structures__matrices__dense_1ga5587c6c4095d1147e35da4860e22df52}

#### `public template<std::size_t Index,typename T,std::size_t Rows,std::size_t Columns>`  <br/>`constexpr const T && `[`get`](#group__numpp__structures__matrices__dense_1ga8a016cefdf00f72d041d313318e7a2fc)`(const dense< T, Rows, Columns > && n)` {#group__numpp__structures__matrices__dense_1ga8a016cefdf00f72d041d313318e7a2fc}

# class `numpp::matrix::dense` {#classnumpp_1_1matrix_1_1dense}

#### Parameters
* `T` arithmetic type contained in matrix class 

* `Rows` number of rows in matrix 

* `Columns` number of columns in matrix

```cpp
#include"numpp/structures/matrices/dense.hpp"
```

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::array< std::array< T, Columns >, Rows > `[`matrix_`](api-numpp_structures_matrices_dense.md#classnumpp_1_1matrix_1_1dense_1a0a1a99929da160a7c41fec853669bf39) | 
`public inline constexpr bool `[`operator==`](#classnumpp_1_1matrix_1_1dense_1a47826545acba433708f30d8d46ed66fa)`(const `[`dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > & a) const` | 
`public inline constexpr bool `[`operator!=`](#classnumpp_1_1matrix_1_1dense_1ab9b6f88f2dec14a80a72e99913a3f068)`(const `[`dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > & a) const` | 
`public inline constexpr size_type `[`size`](#classnumpp_1_1matrix_1_1dense_1ae10fc38c7fc7866eb9e7eced95721197)`() const` | 
`public inline constexpr size_type `[`max_size`](#classnumpp_1_1matrix_1_1dense_1ab5285a02970247cd61d5ec34a387b5b1)`() const` | 
`public inline constexpr size_type `[`row_size`](#classnumpp_1_1matrix_1_1dense_1a2fccc43bbe43b24a927b6ee064b5d76f)`() const` | 
`public inline constexpr size_type `[`column_size`](#classnumpp_1_1matrix_1_1dense_1a19093013442e9a37259a1e793a1e8f91)`() const` | 
`public inline reference `[`operator()`](#classnumpp_1_1matrix_1_1dense_1a87a5f2fd595bd9fa0f91dd6d823dfc0d)`(size_type row,size_type col) noexcept` | 
`public inline constexpr const_reference `[`operator()`](#classnumpp_1_1matrix_1_1dense_1acb213c3d0d2c08160b473f2d08ec4da3)`(size_type row,size_type col) const` | 

## Members

#### `public std::array< std::array< T, Columns >, Rows > `[`matrix_`](api-numpp_structures_matrices_dense.md#classnumpp_1_1matrix_1_1dense_1a0a1a99929da160a7c41fec853669bf39) {#classnumpp_1_1matrix_1_1dense_1a0a1a99929da160a7c41fec853669bf39}

#### `public inline constexpr bool `[`operator==`](#classnumpp_1_1matrix_1_1dense_1a47826545acba433708f30d8d46ed66fa)`(const `[`dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > & a) const` {#classnumpp_1_1matrix_1_1dense_1a47826545acba433708f30d8d46ed66fa}

#### `public inline constexpr bool `[`operator!=`](#classnumpp_1_1matrix_1_1dense_1ab9b6f88f2dec14a80a72e99913a3f068)`(const `[`dense`](#classnumpp_1_1matrix_1_1dense)`< T, Rows, Columns > & a) const` {#classnumpp_1_1matrix_1_1dense_1ab9b6f88f2dec14a80a72e99913a3f068}

#### `public inline constexpr size_type `[`size`](#classnumpp_1_1matrix_1_1dense_1ae10fc38c7fc7866eb9e7eced95721197)`() const` {#classnumpp_1_1matrix_1_1dense_1ae10fc38c7fc7866eb9e7eced95721197}

#### `public inline constexpr size_type `[`max_size`](#classnumpp_1_1matrix_1_1dense_1ab5285a02970247cd61d5ec34a387b5b1)`() const` {#classnumpp_1_1matrix_1_1dense_1ab5285a02970247cd61d5ec34a387b5b1}

#### `public inline constexpr size_type `[`row_size`](#classnumpp_1_1matrix_1_1dense_1a2fccc43bbe43b24a927b6ee064b5d76f)`() const` {#classnumpp_1_1matrix_1_1dense_1a2fccc43bbe43b24a927b6ee064b5d76f}

#### `public inline constexpr size_type `[`column_size`](#classnumpp_1_1matrix_1_1dense_1a19093013442e9a37259a1e793a1e8f91)`() const` {#classnumpp_1_1matrix_1_1dense_1a19093013442e9a37259a1e793a1e8f91}

#### `public inline reference `[`operator()`](#classnumpp_1_1matrix_1_1dense_1a87a5f2fd595bd9fa0f91dd6d823dfc0d)`(size_type row,size_type col) noexcept` {#classnumpp_1_1matrix_1_1dense_1a87a5f2fd595bd9fa0f91dd6d823dfc0d}

#### `public inline constexpr const_reference `[`operator()`](#classnumpp_1_1matrix_1_1dense_1acb213c3d0d2c08160b473f2d08ec4da3)`(size_type row,size_type col) const` {#classnumpp_1_1matrix_1_1dense_1acb213c3d0d2c08160b473f2d08ec4da3}

