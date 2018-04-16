It's a child class extends RecyclerViewItemDecoration，depends on [RecyclerViewGroupAdapter](). It just only use in RecyclerViewGroupAdapter.
继承RecyclerViewItemDecoration的一个子类,依赖[RecyclerViewGroupAdapter]()。只能和RecyclerViewGroupAdapter配合使用。

Use Builder to create, like:  
也是使用Builder方式创建，像这样：  
```java
RecyclerViewGroupItemDecoration.Builder(context).create()
```

# Common Attribute

## drawable
Use a bitmap or ninepatch image as a ItemDecoration.  
使用bitmap或者.9图片作为分割线  
* drawableID(R.drawable.diver)

## color
Change the Color of the ItemDecoration. Use one of these method blow:  
修改分割线的颜色，可以使用下面的方法中其中一种：  
* color(int color)
* color(String colorStr)

## thickness
the thickness of the ItemDecoration.  
分割线的厚度  
* thickness(int thickness)

## dash
If you want to use dash line to make a ItemDecoration, set these <strong>both</strong> attributes  
如果你想要一根虚线作为分割线，需要设置以下属性  
1. dashWidth(int dashWidth) 分割的宽度
2. dashGap(int dashGap) 分割的间隔

# Mode
It has two modes support by the LayoutManager of RecyclerView.   
目前有只支持RecyclerView的两种布局方式。  
1. LinearLayout
2. GridLayout

# More Attribute
## groupType(int viewType)
set the groupType with the RecyclerView.Adapter viewType.  
设置RecyclerView.Adapter所设定的分组类型的viewType。

## LinearLayout

### padding 
* paddingStart(int padding) -- Set paddingStart 设置开始的间距(头)
* paddingEnd(int padding) --  Set paddingEnd 设置结束的间距(尾)

### groupStartVisible/groupEndVisible
* groupStartVisible - Set the fist item  of a group to show  a top/left ItemDecoration 设置分组中第一个item的上面/前面显示一个分割线  
* groupEndVisible - Set the fist item  of a group to show  a bottom/right ItemDecoration 设置分组中第一个item的下面/底面显示一个分割线

## GridLayout

### Control the borders of a group
* groupLeftVisible(boolean visible) -- Set a group if need to show left border 设置是否显示分组的左边界
* groupTopVisible(boolean visible) -- Set a group if need to show top border 设置是否显示分组的上边界
* groupRightVisible(boolean visible) -- Set a group if need to show right border 设置是否显示分组的右边界
* groupBottomVisible(boolean visible) -- Set a group if need to show bottom border 设置是否显示分组的下边界

### Control the spacing when not use drawableID attribute
当不用drawableID这个属性时候可以使用spacing设置item之间的间距  
* gridHorizontalSpacing(int padding) -- Set the horizontalSpacing 设置水平方向间距
* gridVerticalSpacing(int padding) -- Set the VerticalSpacing 设置竖直方向间距
