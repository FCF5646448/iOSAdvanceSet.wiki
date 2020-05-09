### 什么是Block
答：Block是将函数及其执行上下文封装起来的对象。

解析：使用clang将Block编译后发现，对应的block编译成了一个结构体。结构体成员包括：__block_impl子结构体、__main_block_desc_0子结构体、对应函数实体。其中__block_impl包含有
        * isa指针(说明它是一个对象)
        * 一个函数指针
	* 其他

* ：
		* size(block占有的内存大小)
* 对应的函数：
所以说block是一个对象！ 

### Block有哪些类型，类型之间会如何转化？ARC和MRC下有哪些区别？
答：Block分为栈Block（NSStackBlock）、堆block（NSMallocBlock）、全局block（NSGlobalBlock）；分别存储在栈区、堆区、已初始化数据区。 
在ARC下：一个没有使用任何外部变量的block是一个全局block，全局block执行任何copy、release都不会对其内存有什么影响。
