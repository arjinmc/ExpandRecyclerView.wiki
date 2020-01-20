It's a child class extends RecyclerViewItemDecoration. It just only use for sticky head.  
继承RecyclerViewItemDecoration的一个子类。只是用来画sticky head黏贴分组头部。

Also use Builder to create, like:  
也是使用Builder方式创建，像这样：  
```java
RecyclerViewStickyHeadItemDecoration.Builder(context).create()
```

## Attribute

###  groupViewType(int viewType)
Set the viewType of RecyclerViewAdapter for group item. Default value is zero.  
设置RecyclerViewAdapter的分组viewType值。默认是0.