欢迎光临数据结构项目，本项目计划使用c和c++实现常用的数据结构，准备实现的数据结构如下：
1. 向量 vector
2. 列表 list
3. 树
3. 二叉树搜索树
4. 平衡二叉树
5. B树
6. 红黑色
7. 图
8. 字符串算法
9. hash算法
对主要功能接口均提供unit test
## linkedlist 实现
列表类型分为两部分，列表节点和列表类型  
### 列表节点接口说明
操作接口 | 功能
---|---
data() | 当前节点数据对象
pred() | 当前节点前驱节点
next() | 当前节点后继节点
insertAsPrevious() | 在当前节点前面插入节点，并返回新插入的节点位置
insertAsNext() | 在当前节点后面插入节点，并返回新插入的位置
## 列表接口实现
操作接口 | 功能
---|---
size()|返回列表的节点数
first()，last()|返回列表首、末节点的位置
insertAsFirst(e) insertAsLast(e)|在节点首、末位置插入新节点
insertAfter(p,e) insertBefore(p,e)|将e作为p节点的后继、前驱节点
remove(p)|删除p处的对象，返回删除的数据
disordered()|判断节点是否为升序
sort()|将列表按照升序排序
find(e)|查找目标元素e，查找失败返回NULL
search(e)|有序查找目标e，返回不大于e的最大位置
deduplicate()|去除重复节点
uniquify()|在有序列表中去除重复节点
traverse()|遍历所有节点，处理方法由函数对象指定