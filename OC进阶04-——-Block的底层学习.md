#### Block
Block是对函数及其执行上下文封装起来的对象。
* 我们来看看block的基础数据结构：
Block最终被编译之后得到的是一个结构体，结构体内部成员变量有一个 _ _ block _ impl的结构体，它内部包含一个isa指针，一个FunPtr函数指针。所以说block是一个对象，block调用就是函数调用。
* block的类型：block分为NSGlobalBlock、NSMallocBlock、NSStackBlock，它们分别存在在全局数据区、堆区、栈区。并且在**ARC和MRC中有所区别**：
	* 首先无论是ARC和MRC下，只要是没有引用外部变量的block都是NSGlobalBlock，全局block对copy、retain、release没有反应；
	* 其次引用了外部变量的block就变成了栈block。因为一旦使用到了外部变量，就可能因为截获变量而得管理相关内存，此时对栈block进行copy操作，那么就会拷贝到堆区；
	* 栈block变为堆block，存在一些条件：在ARC下：（调用Block的copy方法、将block赋值给__strong修饰的类型或成员变量、block作为返回值时、使用GCD的block等）；在MRC下，（对栈block进行copy操作等）；
* 注意 ：
这里用代码解释一下block在ARC和MRC的区别：
```
void(^block) = ^{};   //没有对外部变量进行任何操作，所以是全局block
int val = 0; 
NSLog("%@",^{val = 1;}); //引用了外部变量，所以这是匿名的block是一个栈block，如果这是对其使用[^{val = 1;} copy],则就会变成一个堆block；
void (^block1) = ^{val=1;}; //注意，在MRC下，block1是一个栈block，因为它引用了外部变量。但是在ARC下，它是一个堆block，因为 = 左侧block1默认是 __ strong类型，相当于上文说的“将block赋值给__strong修饰的类型或成员变量”，所以在ARC下，大部分block其实都是堆block。
```
所以 在MRC中，block属性只能使用copy关键字，在ARC中，block属性可以使用Strong关键字和copy关键字。在实际开发过程中，为了使代码在ARC和MRC中都能使用，所以我们一般推荐使用copy关键字。

* 截获变量：
block最常见的使用常见是异步回调的，也就是说不是顺序执行的，所以就涉及到使用了外部变量的情况下，如果外部变量修改了，会不会影响到block里的使用的问题。block对变量的截获主要分为以下几种情况：
	* block对于全局变量和静态变量是不进行截获的，因为它的作用域足够广，所以可以直接使用；
	* block对于局部的基础数据类型，直接截获其值。也就是说后续的修改跟它没什么关系；
	* block对于局部的对象类型，则是连同其所有权修饰符一起截获；所以这就导致了循环引用的可能性。
* block循环引用：
由于block对局部对象类型的截获变量特性，所以就导致了可能存在的循环引用问题。如果对象类型是 _ _ strong类型的，那么block对其进行截获是会连同所有权修饰符一起截获，也就是说在block内部也是使用了一个 _ _ strong类型的变量强引用了它。所以这就导致了循环引用的问题。所以最好的解决方案就是对截获的变量使用  _ _ weak 的变量去替代它。其次常用的解决循环引用的方法就是断环。

* --block：
什么是 _ _ block? 
添加了 _ _ block修饰符的变量最终会变成一个multiple的结构体，结构体中含有isa指针。也就是说 使用了 _ _ block修饰的变量最终变成了对象。但是在**ARC和MRC下是有区别**的。在MRC下使用 _ _ block修饰的变量，不会增加对象的引用计数；在ARC下，使用 _ _ block修饰的变量，会增加其引用计数。所以就有一道痕经典的面试题:
```
{
    __block id * blockSelf = self;
    _block = ^int(int num){
        return num * blockSelf.var;
    };
    _block(3);
}
//分析：由于在MRC下，__block修饰的变量不会增加引用计数，所以也就不存在强引用的问题，所以这段代码在MRC下是不会有问题的。但是在ARC下，它是存在循环引用的。所以可以使用断环的方式进行处理：
{
    __block id * blockSelf = self;
    _block = ^int(int num){
        int result = num * blockSelf.var;
        blockSelf = nil;
        return result;
    };
    _block(3);
}

```
* block的copy操作：
通过上面的分析，我们知道对全局block进行copy不会有任务反应，对栈block进行copy则会被拷贝到堆上，对堆block进行copy操作则会增加其引用计数。那实际上，对栈block进行copy操作时，在堆上也产生了一个一样的block，同时也使栈block的_ _forwarding指向了堆区的block，所以此时对栈block进行操作实际就是通过_ _forwarding指针找到对应的堆block，然后再进行操作。同时，在MRC下，对栈block进行copy操作就如同执行了一个malloc方法，所以同样存在内存泄漏的问题。
