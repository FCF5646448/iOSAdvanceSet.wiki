#### 情景再现
导入了某个库，提示"dylib: Library not loaded:xxframeworks \n xxx\n Reason: image not found"

#### 问题分析
一个刚导进来的库，提示image not found ，应该是指 镜像找不到。而找不到的原因最大的可能就是“没有编译进来”

#### 解决方法：
1、Build Phases中 New Copy Files Phase ，将 Destination选择Frameworks ，将那个framework添加进来；
2、Build Phases中 Embed Frameworks 将对应frameworks添加进来；
