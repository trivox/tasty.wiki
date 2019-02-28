Стиль форматирования кода в применяется используемый в проекте [LLVM](https://llvm.org/docs/CodingStandards.html).

Ниже следующие ссылки служат источником информации для формирования собственных рекомендаций:
- [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)
- [Chromium C++ style guide](https://chromium.googlesource.com/chromium/src/+/master/styleguide/c++/c++.md), 
- [Chromium C++ Dos and Don'ts](https://chromium.googlesource.com/chromium/src/+/master/styleguide/c++/c++-dos-and-donts.md)
- [Mozilla Coding style](https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/Coding_Style)
- [WebKit Code Style Guidelines](https://webkit.org/code-style-guidelines/)

## Набросок гайдлайна

1. Comment out the reason to deviate code style rules

1. Write comments as English prose, which means they should use proper capitalization, punctuation, etc. Aim to describe what the code is trying to do and why, not how it does it at a micro level.

1. Comment every meaningful statement of headers

1. Good things to talk about here are what happens when something unexpected happens: does the method return null? Abort? Format your hard disk?

1. Use C++ style one line comments (//)