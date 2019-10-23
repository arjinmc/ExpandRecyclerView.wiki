It's a child class extends RecyclerView.ItemDecoration. No need to tell it,it will auto find the RecyclerView LayoutManager when it draws. Use <strong>RecyclerViewGridItemDecoration.Builder(Context).create()</strong> to new a ItemDecoration.  

继承RecyclerView.ItemDecoration的子类。不要告诉它RecyclerView的布局方向。使用<strong>RecyclerViewGridItemDecoration.Builder(Context).create()</strong>的方式创建新的分割线。

# Common Attribute

## color
Change the Color of the ItemDecoration. Use one of these method blow (not support color with alpha):  
修改分割线的颜色，可以使用下面的方法中其中一种(不支持带透明通道的颜色值)：  
* color(int color)
* color(String colorStr)

## horizontalSpacing
The thickness for horizontal spacing between items.  
元素之间的横向间隔，也就是画纵向线的厚度。

## verticalSpacing
The thickness for vertical spacing between items.  
元素之间的纵向间隔，也就是画横向线的厚度。

## borderVisible
Set the border Visible if you need,default value is false.  
设置边框是否可见，默认值是false，不可见。
