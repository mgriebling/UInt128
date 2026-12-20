[![](https://img.shields.io/endpoint?url=https%3A%2F%2Fswiftpackageindex.com%2Fapi%2Fpackages%2Fmgriebling%2FUInt128%2Fbadge%3Ftype%3Dswift-versions)](https://swiftpackageindex.com/mgriebling/UInt128)
[![](https://img.shields.io/endpoint?url=https%3A%2F%2Fswiftpackageindex.com%2Fapi%2Fpackages%2Fmgriebling%2FUInt128%2Fbadge%3Ftype%3Dplatforms)](https://swiftpackageindex.com/mgriebling/UInt128)

# UInt128/Int128
I'm sorry to say that you no longer need this package. Apple has now fully integrated 128-bit integers (both signed and unsigned) into the latest Swift release. If you didn't know, then you need to get out more 😉. At any rate, I will no longer be supporting this library and will likely send it to be archived. (You'll still be able to see and use it but it is dead to me. 🥲) Well onward and upward—maybe next we'll do a UInt256-/Int256-bit package. 🙂 At any rate, I'll be spending a bit of time removing this package in all the places that I've used it.  BTW, for anyone not believing me here an example of what Swift can do now:
```swift
   let x = Int128.max
   let y = Int64.max
   print("128-bit Ints are real \(String(x, radix: 16)) or \(x)")
   print("64-bit Ints are passé \(String(y, radix: 16)) or \(y)")
```
produces the following:
```
128-bit Ints are real 7fffffffffffffffffffffffffffffff or 170141183460469231731687303715884105727
64-bit Ints are passé 7fffffffffffffff or 9223372036854775807
```

A 128-bit unsigned/signed integer implementation with optimized multiplication, division, and string conversions.
The user interface has been changed to be in sync with Apple's released version of the UInt128/Int128.

This package is usually around ten times faster than other UInt128 implementations and roughly the same
speed as Apple's implementation. If you find something faster, please let me know.

This package now supports `StaticBigInt`. Unfortunately, this means you need
to have one of following configurations (or higher) 

1. macOS 13.3+, 
2. iOS 16.4+, 
3. macCatalyst 16.4+, 
4. tvOS 16.4+,
5. watchOS 9.4+

If you don't have these configurations, you need to use a previous release of
UInt128/Int128.

## Installation
This library includes Swift Package support out of the box.
Reference this git repository via XCode to install as a Package.

  - Warning: This interface uses different initializers than earlier versions.

You can also manually copy over the `Sources/(U)Int128.swift` files into your project
and it should work great. This file split duplicates Apple's UInt128 and Int128
files. Note: Some common utilities are located in the `Common.swift` file which
you'll also need if copying to your project.

## Documentation

Please refer to https://mgriebling.github.io/UInt128/documentation/uint128
for the documentation.


