It's a child class extends RecyclerViewItemDecoration. It just only use for linear spacing without any drawable.  
继承RecyclerViewItemDecoration的一个子类。只是用来画空白的线性分割线。

Also use Builder to create, like:  
也是使用Builder方式创建，像这样：  
```java
RecyclerViewLinearSpaceItemDecoration.Builder(context).create()
```

## Attribute 属性

###  margin(int margin)
to <strong>LinearLayout</strong>: control the horizontal or vertical spacing. 控制水平方向的间距或者竖直方向的间距。

### ignoreType
* ignoreTypes(int[])  -- Set the viewTypes of RecyclerView which won't draw a ItemDecoration 设置要忽略不显示分割线的RecyclerView的对应的viewType类型