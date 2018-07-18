## Block
### 数据结构定义
![block_layout](http://p9tzfzpp2.bkt.clouddn.com/block_layout.png)

``` objc
struct Block_descriptor {
    unsigned long int reserved;
    unsigned long int size;
    void (*copy)(void *dst, void *src);
    void (*dispose)(void *);
};
struct Block_layout {
    void *isa;
    int flags;
    int reserved;
    void (*invoke)(void *, ...);
    struct Block_descriptor *descriptor;
    /* Imported variables. */
};

```
通过该图，我们可以知道，一个 block 实例实际上由 6 部分构成：

1. isa 指针，所有对象都有该指针，用于实现对象相关的功能。
2. flags，用于按 bit 位表示一些 block 的附加信息，本文后面介绍 block copy 的实现代码可以看到对该变量的使用。
3. reserved，保留变量。
4. invoke，函数指针，指向具体的 block 实现的函数调用地址。
5. descriptor， 表示该 block 的附加描述信息，主要是 size 大小，以及 copy 和 dispose 函数的指针。
6. variables，capture 过来的变量，block 能够访问它外部的局部变量，就是因为将这些变量（或变量的地址）复制到了结构体中。

### block的三种类型
1. _NSConcreteGlobalBlock 全局的静态 block，不会访问任何外部变量。
2. _NSConcreteStackBlock 保存在栈中的 block，当函数返回时会被销毁。
3. _NSConcreteMallocBlock 保存在堆中的 block，当引用计数为 0 时会被销毁。

block对变量的捕获规则：

1. 静态存储区的变量： 例如全局变量、方法中的static变量引用，可修改。
2. block接受的参数: 传值，可修改，和一般函数的参数相同。
3. 栈变量 (被捕获的上下文变量):const，不可修改。 当block被copy后，block会对 id类型的变量产生强引用。每次执行block时,捕获到的变量都是最初的值。
4. 栈变量 (有__block前缀):引用，可以修改。如果时id类型则不会被block retain,必须手动处理其内存管理。如果该类型是C类型变量，block被copy到heap后,该值也会被挪动到heap

### 变量的捕获

对于 block 外的变量引用，block 默认是将其复制到其数据结构中来实现访问的，如下图所示
![block-capture-1](http://p9tzfzpp2.bkt.clouddn.com/block-capture-1.jpg)
对于用 __block 修饰的外部变量引用，block 是复制其引用地址来实现访问的，如下图所示
![block-capture-2](http://p9tzfzpp2.bkt.clouddn.com/block-capture-2.jpg)

### ARC 对 block 类型的影响

在 ARC 开启的情况下，将只会有 NSConcreteGlobalBlock 和 NSConcreteMallocBlock 类型的 block。

原本的 NSConcreteStackBlock 的 block 会被 NSConcreteMallocBlock 类型的 block 替代。证明方式是以下代码在 XCode 中，会输出 `<__NSMallocBlock__: 0x100109960>`。在苹果的 [官方文档](http://developer.apple.com/library/ios/#releasenotes/ObjectiveC/RN-TransitioningToARC/Introduction/Introduction.html) 中也提到，当把栈中的 block 返回时，不需要调用 copy 方法了。
### @weakify, @strongify 使用

[github 地址](https://gist.github.com/chaoskyme/041628148019749e13f49756010eea94#file-weakstrongproperty-h)

<script src="https://gist.github.com/chaoskyme/041628148019749e13f49756010eea94.js"></script>

1. weakify(self)展开后是: weak typeof(self) weak_self = self;
2. strongify(self)展开后是：strong typeof(self) self = weak_self;
3. 在block中使用strongify(self);的目的是确保在block作用域内self不会被其它线程释放掉
4. 以前我们在block中直接使用__weak_self来解除循环引用。这本身没有问题，之所以还要加strongify(self)就是为了避免block中代码执行过程中由于其它线程释放了self导致block内执行的逻辑出现问题。例如：会出现执行前几句代码时访问self还是存在的，但后面的self调用已经变为nil了
5. 如果是在block外部定义strongify(self)虽然在block中的self还是指向(跳转到定义)这个strongify(self)。但因为方法调用结束后strongify(self)定义的局部self变量被释放了，所以这种做法就回退到了[4]
6. 由5可知，如果block中有多个嵌套的block异步调用，那么每一个block中都要再定义一个strongify(self);
7. 虽然在多层嵌套的block中，定义weakify(self)也是可行的。但是不推荐这么做
8. swift中使用unowned和weak来解决循环引用问题，基本原理同OC。但unowned本质上是__unsafe_unretained即assign，所以使用起来要小心野指针。还是推荐无脑用weak
9. 不过要达到[3]中的效果，就要在当前closure的作用域内retain下self，只不过有个小麻烦是没法像OC中写的那么自然——不能使用self了。例子如下：


``` swift
obj.doSomething {[weak self] in
  if let strong_self = self {
      strong_self.Member_XXX
  }
}
```

总结：多层嵌套的block，只需要对最外层block传入的self进行weak化即可。
### 参考文档：
[谈Objective-C block的实现](https://blog.devtang.com/2013/07/28/a-look-inside-blocks/)
[Objective-C Block 分析](http://chaosky.me/2017/08/31/Objective-C-Block/)
