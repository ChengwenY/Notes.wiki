# RunTime
## 数据结构
[探寻Class本质](https://www.jianshu.com/p/74db5638f34f)
基类 objc_object 
```objc
/// Represents an instance of a class.
struct objc_object {
    Class isa  OBJC_ISA_AVAILABILITY;
};
```
Class
```objc
typedef struct objc_class *Class;
struct objc_class : objc_object {
    // Class ISA;
    Class superclass; 
    cache_t cache;             // formerly cache pointer and vtable
    class_data_bits_t bits;    // class_rw_t * plus custom rr/alloc flags 

}
```
![class_layout.png](http://ww1.sinaimg.cn/large/696ec57dgy1g8xpiem3ccj20qm0chwiu.jpg)
![isa.png](http://ww1.sinaimg.cn/large/696ec57dgy1g8xpiz24a0j20cm0d70uh.jpg)


## Selector SEL 方法签名 IMP
[RunTime](http://liuduo.me/2018/02/01/objective-c-runtime-2-dynamic-typing-and-dynamic-binding/)
`Selector` 是一个字符串，代表一个类方法或实例方法。例如`add:and:`


`SEL` 即Selector类型，它是一个**唯一标识符**，代表某个selector。
编译时创建`SEL selector = @selector(addNumber1:andNumber2:);` 
运行时创建 `SEL selector = NSSelectorFromString(@"addNumber1:andNumber2:");`

方法签名
定义一个方法的参数和返回值类型。OC给对象发送消息时即调用函数时，会被编译成一个C函数的调用`objc_msgSend(id self,SEL _cmd, params)`，这个函数的生成需要知道两个参数，一个是函数名和参数列表，另一个是参数类型和返回值类型。即SEL和方法签名。

IMP 指向方法实现的指针
Method 代表一个方法，包含方法名，方法签名，方法实现
```objc
typedef struct objc_method *Method
struct objc_method {
    SEL _Nonnull method_name                                 OBJC2_UNAVAILABLE;
    char * _Nullable method_types                            OBJC2_UNAVAILABLE;
    IMP _Nonnull method_imp                                  OBJC2_UNAVAILABLE;
} 
```

## 消息传递
传递过程： 
1. 判断receiver是否为nil，也就是objc_msgSend的第一个参数self，也就是要调用的那个方法所属对象
2. 从缓存里寻找，找到了则分发，否则    
3. 利用objc-class.mm中_class_lookupMethodAndLoadCache3方法去寻找selector
    1. 如果支持GC，忽略掉非GC环境的方法（retain等）
    2. 从本class的method list寻找selector，如果找到，填充到缓存中，并返回selector，否则
    3. 寻找父类的method list，并依次往上寻找，直到找到selector，填充到缓存中，并返回selector，否则
    4. 调用_class_resolveMethod，如果可以动态resolve为一个selector，不缓存，方法返回，否则
    5. 转发这个selector，否则
4. 报错，抛出异常
### objc_msgSend 的动作

```objc
id objc_msgSend(id self, SEL op, ...) {
    if (!self) return nil;
	IMP imp = class_getMethodImplementation(self->isa, SEL op);
	imp(self, op, ...); //调用这个函数，伪代码...
}
 
//查找IMP
IMP class_getMethodImplementation(Class cls, SEL sel) {
    if (!cls || !sel) return nil;
    IMP imp = lookUpImpOrNil(cls, sel);
    if (!imp) return _objc_msgForward; //这个是用于消息转发的
    return imp;
}
 
IMP lookUpImpOrNil(Class cls, SEL sel) {
    if (!cls->initialize()) {
        _class_initialize(cls);
    }
 
    Class curClass = cls;
    IMP imp = nil;
    do { //先查缓存,缓存没有时重建,仍旧没有则向父类查询
        if (!curClass) break;
        if (!curClass->cache) fill_cache(cls, curClass);
        imp = cache_getImp(curClass, sel);
        if (imp) break;
    } while (curClass = curClass->superclass);
 
    return imp;
}
```

### 方法缓存
[方法缓存](https://tech.meituan.com/2015/08/12/deep-understanding-object-c-of-method-caching.html)
```objc
struct cache_t {
    struct bucket_t *_buckets; //散列表
    mask_t _mask;  // 散列表长度 - 1 
    mask_t _occupied; //已缓存方法的数量
    ...
}
struct bucket_t {
private:
    cache_key_t _key; //SEL 作为key
    IMP _imp; //函数指针

public:
    inline cache_key_t key() const { return _key; }
    inline IMP imp() const { return (IMP)_imp; }
    inline void setKey(cache_key_t newKey) { _key = newKey; }
    inline void setImp(IMP newImp) { _imp = newImp; }

    void set(cache_key_t newKey, IMP newImp);
};
```

## 消息转发

### 动态类型 动态绑定 动态方法解析 内省

**动态类型**：指对象的具体类型在运行时才能决定。 如 id类型。
**静态类型**（如NSNumber *）编译时编译器会做类型检查，保证调用或传参时类型正确。但动态如 id<protocol> 不会做类型检查。

**动态绑定**：指把消息映射到方法实现的过程是在运行时，不是在编译时完成的。
如：
```objc
id computer = [[Computer alloc] initWithBrand:@"Dell"];
[computer logInfo];
```
Objective-C 对于消息传递（方法调用）的处理可以简化为下面三个步骤：

1. 决定消息接受者的类型（动态类型）
2. 决定消息对应的方法实现（动态绑定）
3. 调用方法

**内省**: `isKindOfClass:` `respondsToSelector:` `methodSignatureForSelector:`

**动态方法决议**

1.OC 消息转发时会调用 `+ resolveInstanceMethod:` `+ resolveClassMethod:`，允许用户在此时为该Class添加动态实现。如果有实现，调用并返回。如果仍没实现，继续下面的动作。(动态添加方法可在此步骤,dynamic 属性就与这个过程有关，当一个属性声明为 dynamic 时 就是告诉编译器：开发者一定会添加 setter/getter 的实现，而编译时不用自动生成。)

2.调用forwardingTargetForSelector:方法，尝试找到一个能响应该消息的对象。如果获取到，则直接转发给它。如果返回了nil，继续下面的动作。

3.调用methodSignatureForSelector:方法，尝试获得一个方法签名。如果获取不到，则直接调用doesNotRecognizeSelector抛出异常。

4.调用forwardInvocation:方法，将地3步获取到的方法签名包装成Invocation传入，如何处理就在这里面了。

##Q&A
[为什么category中不能添加实例变量](https://www.jianshu.com/p/072c772ea963)
