An item click listener for RecyclerView.  
RecyclerView的item点击监听器。

There is a sample:  
这是一个例子:

```code 
mRecyclerView.addOnItemTouchListener(new OnRecyclerViewItemClickListener() {
    @Override
    public void onItemClick(RecyclerView.ViewHolder viewHolder, int position) {
  		//do your thing
    }
});
```