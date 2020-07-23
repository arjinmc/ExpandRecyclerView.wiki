An abstract class to define wrapper for item type。  
一个抽象了来封装不同的item类型

## getLayout() 
You can define your item layout resource id like R.layout.xxxxx  
你可以在这定义你的布局文件，用R.layout.xxxxx.

## onBind() 
You can get the elements of the layout view more convinient with "holder.getView(int resId)".  
你可以在这绑定你的布局的具体内容，通过"holder.getView(int resId)"绑定相应的控件。

## getViewType()
You can define item view type here. Must viewType >= zero.  
你可以在这定义这个item的type类型， 必须viewType大于等于0.

There is a sample:  
这是一个例子:

```code 
/**
 * define item wrapper
 */
private RecyclerViewItemWrapper mRvItem = new RecyclerViewItemWrapper<Car>() {
    @Override
    public int getLayoutResId() {
        return R.layout.item_list_type1;
    }

    @Override
    public void onBind(RecyclerViewViewHolder holder, int position, Car car) {
        TextView tvContent = holder.getView(R.id.tv_content);
        tvContent.setText(car.getBrand());
    }

    @Override
    public int getViewType() {
        return 1;
    }
};
```