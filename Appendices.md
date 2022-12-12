# Appendices

- [Appendices](#appendices)
  - [Parallelization in Java](#parallelization-in-java)
    - [Fast String Searching in Sparser](#fast-string-searching-in-sparser)

## Parallelization in Java

There are [three techniques](https://cr.openjdk.java.net/~vlivanov/talks/2019_CodeOne_MTE_Vectors.pdf) to achieve code vectorization in JVM within a single core:

- Auto Vectorization - giving some hints to compiler/runtime hoping it vectorizes.
- Intrinsics - using intrinsified methods. "A method is intrinsified if the HotSpot VM replaces the annotated method with hand-written assembly and/or hand-written compiler IR -- a compiler intrinsic -- to improve performance".
- Vector API  - writing explicit vectorized code(availabe Java 16+).

### Fast String Searching in Sparser

The performance of the string searching algorithm being used is paramount to Sparser in that long search times have direct diminishing influence on the overall filtering performance. To fully exploit hardware to the best to achieve good performance, we could go on these roads:

- Implement a fast string search algorithm using Vector API
- Implement a fast string search algorithm in C/C++ and call it through JNI
- Rely on Java intrinsics

We have chosen to rely on intrinsics as Vector API requires JDK16+(which hasn't been adopted by many projects yet) and overhead imposed by JNI is high for our purposes.

Analyzing intrinsics for `String::indexOf(String)`([this](http://hg.openjdk.java.net/jdk/jdk11/file/1ddf9a99e4ad/src/hotspot/cpu/x86/macroAssembler_x86.cpp#l6710), [this](http://hg.openjdk.java.net/jdk/jdk11/file/1ddf9a99e4ad/src/hotspot/cpu/x86/macroAssembler_x86.cpp#l6889), ...) method in HotSpot codebase for x86 architecture, we observe that the VM has intrinsics for different cases. For example, search for a substring with less than eight characters is implemented differently and, in fact, faster as the substring is loaded only once during the entire search. We take advantage of this in Sparser: while deriving filters, strings with number of characters greater than seven are tokenized into smaller ones.
