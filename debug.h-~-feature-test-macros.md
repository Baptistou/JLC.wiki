```c++
#define __cpp_feature /* implementation defined */
```

### Description

Provides a set of preprocessor macros which detects the presence of C++ standard features.

### Feature test macros

| C++ version   | Macro                             | Feature                                                          |
|---------------|-----------------------------------|------------------------------------------------------------------|
| 2011          | __cpp_alias_templates             | alias for template types with ```using``` directive              |
| 2011          | __cpp_alignas                     | specifier ```alignas```                                          |
| 2011          | __cpp_attributes                  | attributes                                                       |
| 2011          | __cpp_auto_type                   | type ```auto```                                                  |
| 2011          | __cpp_constexpr                   | constant expressions specifier ```constexpr```                   |
| 2011          | __cpp_decltype                    | function ```decltype```                                          |
| 2011          | __cpp_default_function_template_args | default value on function template arguments                  |
| 2011          | __cpp_defaulted_functions         | defaulted functions                                              |
| 2011          | __cpp_delegating_constructors     | delegating constructors                                          |
| 2011          | __cpp_deleted_functions           | deleted functions                                                |
| 2011          | __cpp_explicit_conversion         | explicit specifier on conversion operators                       |
| 2011          | __cpp_forwarding_references       | forwarding references                                            |
| 2011          | __cpp_generalized_initializers    | generalized initializers                                         |
| 2011          | __cpp_implicit_moves              | implicit moves on function return                                |
| 2011          | __cpp_inheriting_constructors     | inheriting constructors                                          |
| 2011          | __cpp_initializer_lists           | initializer_lists                                                |
| 2011          | __cpp_inline_namespaces           | inline specifier on namespaces                                   |
| 2011          | __cpp_lambdas                     | lambdas                                                          |
| 2011          | __cpp_local_type_template_args    | local type in template argument                                  |
| 2011          | __cpp_noexcept                    | specifier ```noexcept``` and operator ```noexcept(bool)```       |
| 2011          | __cpp_nsdmi                       | non-static data member initializer                               |
| 2011          | __cpp_nullptr                     | keyword ```nullptr``` and type ```nullptr_t```                   |
| 2011          | __cpp_override_control            | virtual function specifiers ```final``` and ```override```       |
| 2011          | __cpp_range_based_for             | range based for loop                                             |
| 2011          | __cpp_raw_strings                 | raw string literals ```R"string"```                              |
| 2011          | __cpp_ref_qualifiers              | member function reference qualifiers                             |
| 2011          | __cpp_regex                       | regular expressions ```std::regex```                             |
| 2011          | __cpp_reserved_user_defined_literals | user defined literals with reserved identifier (GCC only)     |
| 2011          | __cpp_rvalue_references           | rvalue references (&&)                                           |
| 2011          | __cpp_static_assert               | function ```static_assert(bool)```                               |
| 2011          | __cpp_strong_enums                | types ```enum class {}``` and ```enum struct {}```               |
| 2011          | __cpp_thread_local                | keyword ```thread_local```                                       |
| 2011          | __cpp_trailing_return             | function trailing return specifier                               |
| 2011          | __cpp_unicode_characters          | unicode character types ```char16_t``` and ```char32_t```        |
| 2011          | __cpp_unicode_literals            | unicode string literals ```U"string"```                          |
| 2011          | __cpp_unrestricted_unions         | unrestricted unions                                              |
| 2011          | __cpp_user_defined_literals       | user defined literals                                            |
| 2011          | __cpp_variadic_templates          | variadic templates                                               |
| 2014          | __cpp_aggregate_nsdmi             | aggregate with non-static data member initializer                |
| 2014          | __cpp_binary_literals             | binary literals ```0b‭00101010‬```                                 |
| 2014          | __cpp_contextual_conversions      | contextual conversions                                           |
| 2014          | __cpp_decltype_auto               | function ```decltype``` with type ```auto```                     |
| 2014          | __cpp_digit_separators            | digit separators                                                 |
| 2014          | __cpp_generic_lambdas             | generic lambdas                                                  |
| 2014          | __cpp_init_captures               | generalized lambda captures                                      |
| 2014          | __cpp_relaxed_constexpr           | relaxed constant expression rules                                |
| 2014          | __cpp_return_type_deduction       | ```auto``` return type deduction                                 |
| 2014          | __cpp_runtime_arrays              | runtime variable length arrays                                   |
| 2014          | __cpp_sized_deallocation          | sized deallocation                                               |
| 2014          | __cpp_variable_templates          | variable templates                                               |
| 2017          | __cpp_aggregate_bases             | extension to aggregate initialization                            |
| 2017          | __cpp_aligned_new                 | dynamic memory allocation for over-aligned data                  |
| 2017          | __cpp_capture_star_this           | lambda capture of ```*this``` by value as ```[=,*this]```        |
| 2017          | __cpp_deduction_guides            | class template deduction guides                                  |
| 2017          | __cpp_enumerator_attributes       | attributes on enumerators                                        |
| 2017          | __cpp_fold_expressions            | fold expressions                                                 |
| 2017          | __cpp_guaranteed_copy_elision     | guaranteed copy elision through simplified value categories      |
| 2017          | __cpp_hex_float                   | hexadecimal floating literals                                    |
| 2017          | __cpp_if_constexpr                | constant expression condition statement ```if constexpr```       |
| 2017          | __cpp_inline_variables            | ```inline``` specifier on variables                              |
| 2017          | __cpp_namespace_attributes        | attributes on namespace                                          |
| 2017          | __cpp_noexcept_function_type      | exception specification as part of the function type             |
| 2017          | __cpp_nontype_template_args       | non-type template arguments converted as constant expression     |
| 2017          | __cpp_nontype_template_parameter_auto | type ```auto``` as non-type template parameter               |
| 2017          | __cpp_structured_bindings         | structured bindings/decomposition                                |
| 2017          | __cpp_template_template_args      | matching of template template argument                           |
| 2017          | __cpp_variadic_using              | variadic ```using``` statement                                   |
| 2020          | __cpp_aggregate_paren_init        | aggregate initialization from a parenthesized list               |
| 2020          | __cpp_char8_t                     | unicode character type ```char8_t```                             |
| 2020          | __cpp_conditional_explicit        | operator ```explicit(bool)```                                    |
| 2020          | __cpp_consteval                   | immediate function specifier ```consteval```                     |
| 2020          | __cpp_constexpr_dynamic_alloc     | constant expression dynamic allocation in containers             |
| 2020          | __cpp_constinit                   | static initialization specifier ```constinit```                  |
| 2020          | __cpp_coroutines                  | coroutines                                                       |
| 2020          | __cpp_impl_destroying_delete      | efficient sized delete for variable sized classes                |
| 2020          | __cpp_impl_three_way_comparison   | three way comparison operator ```operator<=>```                  |
| 2020          | __cpp_modules                     | modules                                                          |
| 2020          | __cpp_nontype_template_parameter_class | class types as non-type template parameter                  |
| 2020          | __cpp_using_enum                  | statement ```using``` on enum names and enumerators              |

### Examples

```c++
#include <JLC/debug.h>

#ifdef __cpp_lambdas
#include <functional>
#endif

#ifdef __cpp_initializer_lists
#include <initializer_list>
#endif

#ifdef __cpp_regex
#include <regex>
#endif
```

### See also

- [debug.h]
- https://en.cppreference.com/w/cpp/feature_test

[debug]: https://github.com/Baptistou/JLC/wiki/debug.h
