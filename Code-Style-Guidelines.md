By default it is recommended to use guideline of [LLVM](https://llvm.org/docs/CodingStandards.html) project.

There are some other guides below that can also inspire us:
- [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)
- [Chromium C++ style guide](https://chromium.googlesource.com/chromium/src/+/master/styleguide/c++/c++.md), 
- [Chromium C++ Dos and Don'ts](https://chromium.googlesource.com/chromium/src/+/master/styleguide/c++/c++-dos-and-donts.md)
- [Mozilla Coding style](https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/Coding_Style)
- [WebKit Code Style Guidelines](https://webkit.org/code-style-guidelines/)

## Style guideline draft

1. Comment out the reason to deviate code style rules

1. Write comments as English prose, which means they should use proper capitalization, punctuation, etc. Aim to describe what the code is trying to do and why, not how it does it at a micro level.

1. Comment every meaningful statement of headers

1. Good things to comment what happens when something unexpected happens inside a method/function: does the method return null? Abort? Format your hard disk?

1. Use C++ style one line comments (//)

1. Use include guards in headers

1. Prefer includes to be listed in this order (from general to specific, except main module header):

   * THIS module headers
   * standard library headers
   * POSIX headers
   * tasty kernelspace headers
   * local directory headers

1. Do includes in headers only if you have to. Let includes and other necessities for an implementation be only in .cpp-files. In general, make headers contain only those things, that are needed for API.

1. Make code width within 80 columns

1. Use 4-space indentation

1. Treat compiler warnings as errors

1. Write it portable. Carefully divide generic code and platform-dependent one.

1. Do not use RTTI or exceptions

1. Do not use Static Constructors (e.g. global variables whose types have a constructor or destructor). Be sure about initialization flow every time.

1. Use struct only when you do not care about encapsulation. In all other cases use classes.