![C](https://img.shields.io/badge/c-%2300599C.svg?style=flat&logo=c&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Status](https://img.shields.io/badge/status-active-success.svg)

# Python-Style Lists in C 

A lightweight C library that brings the flexibility of Python's dynamic lists into C. It uses dynamic memory allocation to allow arrays to grow on the fly, featuring a custom `list()` initialization and a dynamic `append()` function.

right now present as a stand off program,has append function currently.
   
### Installation

1.  Clone the repository:
    ```bash
    git clone [https://github.com/Thanmay121/List-extension-in-C-using-dyamic-memory-allocation.git](https://github.com/Thanmay121/List-extension-in-C-using-dyamic-memory-allocation.git)
    ```
2.  Navigate to the project directory:
    ```bash
    cd List-extension-in-C-using-dyamic-memory-allocation
    ```

### Usage

Currently, the project functions as a drop-in file. 

1. Ensure `pylist.c` is in your working directory.
2. Include it at the top of your main C file:
    ```c
    #include "pylist.c"
    ```
3. Initialize a list and use the `append` function using pointers. Here is the basic conceptual syntax:

    ```c
    #include <stdio.h>
    #include "pylist.c"

    int main() {
        // Initialize your list using the custom list() function
        // Format: list(length_of_list, elements)
        
        // Append a new element to the existing list
        // Format: append(list_name, element)
        
        return 0;
    }
    ```
*(Note: Including a `.c` file directly is great for quick standalone testing. As the project grows, consider splitting the declarations into a `.h` header file!)*

## Project Structure

* `pylist.c`: The core implementation file containing the dynamic memory allocation logic for `list()` and `append()`.
