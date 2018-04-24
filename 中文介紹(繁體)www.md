# DotzuX

[![Build Status](https://travis-ci.org/DotzuX/DotzuX.svg?branch=master)](https://travis-ci.org/DotzuX/DotzuX)
[![Codacy Badge](https://api.codacy.com/project/badge/Grade/6aac8606d10f403a811cafdf870bb552)](https://www.codacy.com/app/DotzuX/DotzuX?utm_source=github.com&amp;utm_medium =referral&amp;utm_content=DotzuX/DotzuX&amp;utm_campaign=Badge_Grade)
[![CocoaPods Compatible](https://img.shields.io/cocoapods/v/DotzuX.svg)](https://img.shields.io/cocoapods/v/DotzuX.svg)
[![Carthage Compatible](https://img.shields.io/badge/Carthage-compatible-4BC51D.svg?style=flat)](https://github.com/Carthage/Carthage)
![Platform](https://img.shields.io/badge/platforms-iOS%208.0+-blue.svg)
![Languages](https://img.shields.io/badge/languages-Swift%20%7C%20ObjC-orange.svg)
[![codecov](https://codecov.io/gh/DotzuX/DotzuX/branch/master/graph/badge.svg)](https://codecov.io/gh/DotzuX/DotzuX)
<img src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat" alt="License MIT"/>

## 預覽

![example](https://raw.githubusercontent.com/DotzuX/DotzuX/master/pic/example.gif)

## 安裝

### CocoaPods

```ruby
platform :ios, '8.0'
use_frameworks!

target 'YourTargetName' do
    pod 'DotzuX', :configurations => ['Debug']
end
```

### Carthage

```ogdl
github "DotzuX/DotzuX"
```

> 警告：不要在正式發布版中(比如發佈到AppStore)導入`DotzuX.framework`，因為`DotzuX`內部使用了Apple的私有API，並且`DotzuX`使用了`hook`，可能會帶來不可預知的風險。閱讀這篇[集成指南](https://github.com/DotzuX/DotzuX/wiki/%E9%9B%86%E6%88%90%E6%8C%87%E5%8D%97)，了解如何僅在`Debug`環境下導入`DotzuX.framework`。

## 使用

### Swift

    //Step 1.
    #if DEBUG
        import DotzuX
    #endif

    //Step 2.
    #if DEBUG
        DotzuX.enable()
    #endif

    //Step 3.
    public func print<T>(file: String = #file, function: String = #function, line: Int = #line, _ message: T, color: UIColor = .white) {

        #if DEBUG
            swiftLog(file, function, line, message, color)
        #endif
    }


### Objective-C

    //Step 1.
    #ifdef DEBUG
        @import DotzuX;
    #endif

    //Step 2.
    #ifdef DEBUG
        [DotzuX enable];
    #endif

    //Step 3.
    #ifdef DEBUG
        #define NSLog(fmt, ...) [DotzuX objcLog:[[NSString stringWithUTF8String:__FILE__] lastPathComponent] :NSStringFromSelector(_cmd) :__LINE__ :(fmt, ##__VA_ARGS__) :[UIColor whiteColor]]
    #else
        #define NSLog(fmt, ...) nil
    #endif

> 更多高級用法，請查看示例代碼。

> 注意：如果項目使用了Swift和Objective-C混編，請小心使用`Other Swift Flags`和`Preprocessor Macros`，可以參考[這裡](https://stackoverflow.com/questions/24111854/in-absence -of-preprocessor-macros-is-there-a-way-to-define-practical-scheme-spe)。

## TODO

- 單元測試 (Unit Testing)