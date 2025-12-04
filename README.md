<!---
{
  "id": "2ad3a473-2965-40ad-ab86-891dcfeed508",
  "depends_on": ["3d0ad147-62b6-44c1-8263-ad4d8340422a"],
  "author": "Stephan Bökelmann",
  "first_used": "2025-12-04",
  "keywords": ["C++", "Header-only library", "CMake", "Project structure"]
}
--->

# Using a Custom Header-Only `.hpp` Library in a CMake Project

> In this exercise you will learn how to organize and include a self-written header-only C++ library in your CMake-based project. Furthermore we will explore the role of CMake's `INTERFACE` libraries and include paths.

## Introduction

As you begin to modularize your C++ code, one of the simplest and most powerful techniques is the creation of header-only libraries. A **header-only library** is a collection of `.hpp` or `.h` files that contain full implementations—typically through `inline` functions, `constexpr` expressions, or templates. These libraries are extremely portable and require no compilation step, which makes them ideal for utility functions, math routines, or logging helpers.

In a CMake-based project, such libraries can be modeled using the `INTERFACE` keyword in `add_library()`. This signals to CMake that the target does not produce a compiled object, but instead serves to propagate include directories or compile options to dependent targets. In this exercise, you will write a small utility function inside a `.hpp` file, include it in your main program, and configure CMake to properly expose the library using target-based include directories.

By doing so, you'll not only solidify your understanding of project structure and header inclusion, but also learn to use CMake idioms that scale to larger systems. Header-only libraries are widely used in modern C++ development and mastering their integration is a foundational skill.

### Further Readings and Other Sources

* CMake: [https://cmake.org/cmake/help/latest/command/target_include_directories.html](https://cmake.org/cmake/help/latest/command/target_include_directories.html)
* C++ Best Practices by Jason Turner: [https://github.com/lefticus/cppbestpractices](https://github.com/lefticus/cppbestpractices)
* ISO C++ Core Guidelines: [https://isocpp.github.io/CppCoreGuidelines](https://isocpp.github.io/CppCoreGuidelines)
* YouTube: *Modern CMake Series* by JetBrains

---

## Tasks

### 1. Create project folders

Begin with the following structure:

```bash
mkdir cpp_headeronly
cd cpp_headeronly
mkdir -p src libs/mathutils
```

* `src/`: main program
* `libs/mathutils/`: header-only library

### 2. Write the header-only library

Create `libs/mathutils/mathutils.hpp`:

```cpp
#ifndef MATHUTILS_HPP
#define MATHUTILS_HPP

namespace mathutils {
    int factorial(int n) {
        return (n <= 1) ? 1 : n * factorial(n - 1);
    }
}

#endif // MATHUTILS_HPP
```

This file defines a small recursive utility function using `constexpr`.

### 3. Write the main program

Create `src/main.cpp`:

```cpp
#include <iostream>
#include "../libs/mathutils/mathutils.hpp"

int main() {
    std::cout << "factorial(5) = " << mathutils::factorial(5) << std::endl;
    return 0;
}
```

### 4. Create the root `CMakeLists.txt`

In the project root, create `CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.10)
project(HeaderOnlyDemo VERSION 1.0 LANGUAGES CXX)

add_library(mathutils INTERFACE)
target_include_directories(mathutils INTERFACE libs/mathutils)

add_executable(headeronlyapp src/main.cpp)
target_link_libraries(headeronlyapp PRIVATE mathutils)
```

### 5. Configure and build

Run the following in your shell:

```bash
cmake -B build
cmake --build build
```

### 6. Run the program

```bash
./build/headeronlyapp
```

Expected output:

```
factorial(5) = 120
```

---

## Questions

**1. What does `add_library(mathutils INTERFACE)` do in this context?**

<details>
<summary>Click to reveal answer</summary>

It declares a CMake target that doesn't produce compiled code but allows include directories (and optionally compiler flags) to be attached and propagated to dependent targets.

</details>

**2. Why do we use `target_include_directories(mathutils INTERFACE ...)` instead of modifying global include paths?**

<details>
<summary>Click to reveal answer</summary>

Target-based includes promote encapsulation and scalability. This ensures only targets that link `mathutils` can access its headers, reducing namespace pollution and accidental coupling.

</details>

**3. What happens if you forget to include `mathutils` in `target_link_libraries()`?**

<details>
<summary>Click to reveal answer</summary>

The compiler will fail to find the `mathutils.hpp` header during compilation of `main.cpp` since the include path won’t be known.

</details>

---

## Advice

Header-only libraries can drastically simplify your build system, especially during early prototyping or for utility functionality. However, be mindful of potential downsides such as longer compile times or increased binary size due to inlined code. By organizing them in clearly separated folders and using `INTERFACE` targets in CMake, you maintain flexibility and clarity in your project layout. Always prefer target-based linking and avoid global configuration commands where possible. The techniques you applied here will also be used when incorporating external header-only libraries like `fmt`, `spdlog`, or `Catch2`. In upcoming exercises, you'll apply the same principles to libraries with compiled `.cpp` implementations, further enhancing modularity.
