### Category学习


### association学习


### 通知的实现原理


### KVO的实现原理
注：本例中的类名是A，属性名是B，对应的成员变量是_B：

KVO 也是使用观察者模式进行开发的。

KVO 的实现原理是在runtime中，系统为当前类A动态生成了一个NSNotifying-A的子类。然后使用isa混写技术，将类A的isa指针指向NSNotifying-A。然后重写了对应属性B的setter方法：
```oc
- (void)setB:(id)obj
{
    [self willChangeValueForKey:@"keyPath"];
    [super setB:obj]; //调用原类的实现
    [self didChangeValueForKey:@"keyPath"];
}
```
需要注意的几点：
* 主要是通过重写属性的setter方法实现的，所以对成员变量_B进行赋值不会触发KVO，需要手动KVO实现（也就是在赋值前后加上willChangeValueForKey和didChangeValueForKey方法）；
* KVC的setValue:ForKey:也能触发KVO，这也是KVC和KVO直接的联系；
* isa混写技术：通过给NSObject添加一个分类，分类里调用C函数objc_setClass来修过isa指向。
```
//实现主体：
#import "NSObject+SetClass.h"
#import <objc/runtime.h>
@implementation NSObject(SetClass)
- (void)setClass:(Class)aclass {
   objct_setClass(self,aclass); //注意这里要确定两个类的size一样，通常需添加一个class_getInstanceSize的判断
}
@end

//使用：
A *a = [[A alloc]init];
[a setClass:[B class]];
```

### KVC的实现