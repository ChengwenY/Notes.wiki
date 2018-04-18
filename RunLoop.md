## 简介
NSRunLoop 是对CFRunLoop的上层封装
## RunLoops in Cocoa
* 系统级：GCD, mach kernel , block, pthread
* 应用级：NSTimer, UIEvent, Autorelease(面试中终归说到Runloop),NSObject (NSDelayedPerforming),NSObject(NSThreadPerformAddition),CADisplayLink,CATransition,CAAnimation, dispatch_get_main_queue(),NSURLConnection, AFNetworking, NSPort。

## 在Main Thread堆栈中处的位置
堆栈最底层是start(dyld)，往上依次是main，UIApplication(main.m) -> GSEventRunModal(Graphic Services) -> RunLoop(包含CFRunLoopRunSpecific，__CFRunLoopRun，__CFRunLoopDoSources0，CFRUNLOOP_IS_CALLING_OUT_TO_A_SOURCE0_PERFORM_FUNCTION) -> Handle Touch Event

## 原理
## 构成元素
>                       CFRunLoop ---> thread
>                            |
>                            |
>                      CFRunLoopMode
>                        /   |   \
>                     /      |      \
>                   /        |        \
>  CFRunLoopSource   CFRunLoopTimer  CFRunLoopObserver

## CFRunLoopMode

### 特性
> RunLoop 在同一段时间只能且必须在一种特定的Mode下Run
> 更换Mode时，需要停止当前Loop,然后重启新Loop
> Mode是iOS App 滑动顺畅的关键
> 可以自己定制Mode（基本不会）

### 几种Mode
*NSDefaultRunLoopMode：默认，空闲状态
*UITrackingRunLoopMode：ScrollView滑动时
*UIInitializationRunLoopMode：启动时
*NSRunLoopCommonModes：Mode集合 Timer计时会被scrollView的滑动影响的问题可以通过将timer添加到NSRunLoopCommonModes来解决


### CFRunLoopTimer
NSTimer是对RunLoopTimer的封装

```objective-c
+ (NSTimer *)timerWithTimeInterval:(NSTimeInterval)ti invocation:(NSInvocation *)invocation repeats:(BOOL)yesOrNo;
+ (NSTimer *)scheduledTimerWithTimeInterval:(NSTimeInterval)ti invocation:(NSInvocation *)invocation repeats:(BOOL)yesOrNo;

- (void)performSelector:(SEL)aSelector withObject:(id)anArgument afterDelay:(NSTimeInterval)delay inModes:(NSArray *)modes;

+ (CADisplayLink *)displayLinkWithTarget:(id)target selector:(SEL)sel;
- (void)addToRunLoop:(NSRunLoop *)runloop forMode:(NSString *)mode;
```

### CFRunLoopSource

* Source 是RunLoop的数据源抽象类（protocol）
* RunLoop 定义了两个Version的Source:
> 1. Source0: 处理App内部事件，App自己负责管理（触发），如UIEvent,CFSocket
> 2. Source1: 由RunLoop和内核管理，Mach port（Mattt 大神写过文章） 驱动，如CFMachPort,CFMessagePort

### CFRunLoopObserver

向外界报告RunLoop当前状态的更改，框架中很多机制都由RunLoopObserver触发，如CAAnimation.
```objective-c
typedef CF_OPTIONS(CFOptionFlags, CFRunLoopActivity) {
     kCFRunLoopEntry = (1UL << 0),
     kCFRunLoopBeforeTimers = (1UL << 1),
     kCFRunLoopBeforeSources = (1UL << 2),
     kCFRunLoopBeforeWaiting = (1UL << 5),
     kCFRunLoopAfterWaiting = (1UL << 6),
     kCFRunLoopExit = (1UL << 7),
     kCFRunLoopAllActivities = 0x0FFFFFFFU
};
```

### RunLoopObserver 与AutoRelease Pool

UIKit 通过RunLoopObserver 在RunLoop两次Sleep间对AutoreleasePool进行pop和push，将这次Loop中产生的Autorelease对象释放.

App启动后，苹果在主线程 RunLoop 里注册了两个 Observer，其回调都是 _wrapRunLoopWithAutoreleasePoolHandler()。

第一个 Observer 监视的事件是 Entry(即将进入Loop)，其回调内会调用 _objc_autoreleasePoolPush() 创建自动释放池。其 order 是-2147483647，优先级最高，保证创建释放池发生在其他所有回调之前。

第二个 Observer 监视了两个事件： BeforeWaiting(准备进入休眠) 时调用_objc_autoreleasePoolPop() 和 _objc_autoreleasePoolPush() 释放旧的池并创建新池；Exit(即将退出Loop) 时调用 _objc_autoreleasePoolPop() 来释放自动释放池。这个 Observer 的 order 是 2147483647，优先级最低，保证其释放池子发生在其他所有回调之后。

在主线程执行的代码，通常是写在诸如事件回调、Timer回调内的。这些回调会被 RunLoop 创建好的 AutoreleasePool 环绕着，所以不会出现内存泄漏，开发者也不必显示创建 Pool 了。

> AutoRelease Pool 原理 [AutoRelease原理](http://blog.sunnyxx.com/2014/10/15/behind-autorelease/)
