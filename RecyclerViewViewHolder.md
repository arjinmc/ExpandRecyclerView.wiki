A class extends RecyclerView.ViewHolder. You can get the elements of the view more convinient with "getView(int resId)".  
继承RecyclerView.ViewHolder的类。你可以通过"getView(int resId)"更方便的拿到view的中的元素。

There is a sample:  
这是一个例子:

```code 
TextView tvGroup = holder.getView(R.id.tv_group);
tvGroup.setText(car.getGroup());
```