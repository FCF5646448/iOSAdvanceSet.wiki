### Category学习


### association学习


### 通知的实现原理


### KVO的实现原理
注：本例中的类名是A，属性名是B，对应的成员变量是_B：
KVO是OC观察者模式的实践之一。KVO的实现原理是通过Runtime的**isa混写**技术给当前对象A生成一个NSNotifying_A的子类，然后重写所要监听的属性的Setter方法，Setter方法里会调用willChangeValueForKey:和didChangeValueForKey:方法。然后就会在ObserveValueForKey里监听到变化。
```oc
- (void)setB:(id)obj
{
    [self willChangeValueForKey:@"B"];
    [super setB:obj]; //调用原类的实现
    [self didChangeValueForKey:@"B"];
}
```
注意：
* kvo触发的关键点在于重写了属性的Setter方法，所以直接给成员变量 _ B赋值是不会触发KVO的。
* KVC的setValue:ForKey:也能触发KVO，这也是KVC和KVO直接的联系；

### KVC的实现
KVC——KeyValueCoding键值编码。是苹果给NSObject添加的一个分类，它可以无需直接访问存Setter、取getter方法就能对属性进行操作(**所以这违反了面向对象的"封装性"的特性**)。主要的方法是setValueForKey:和valueForKey: 及KeyPath的变种。

注意：
* valueForKey:的时候会先按照getKey:、key、isKey、 _ key的顺序查找方法，然后判断accessInstanceVariablesDirectly，走后续流程；
* setValue:forKey：的时候先按照setKey:、 _ setKey:的顺序查找方法，然后判断accessInstanceVariablesDirectly，走后续流程；
* accessInstanceVariablesDirectly 设置为YES，则如果没有找到setKey，会按照 _ key， _ iskey，key，iskey的顺序搜索成员变量，设置成NO就不这样搜索。
* 如果传入的Value值为nil，则会调用setNilValueForKey方法；
* 如果key不存在且没有搜索到和key有关的字段和属性，则会调用valueForUndefinedKey函数。


### 名词解析
* **isa混写**：isa指针指向当前对象所对应的类，也可以说有isa指针的结构体就是一个对象，比如block和runloop。isa混写技术是指在运行时改变isa的指向，实现动态修改对象的类。具体是实现方案是通过给NSObject添加一个分类，分类里调用C函数objc_setClass来修过isa指向
```OC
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