An item long click listener for RecyclerView.  
RecyclerView的一个长按点击器。

There is a sample:  
这是一个例子:

```code 
mRecyclerView.addOnItemTouchListener(new OnRecyclerViewItemLongClickListener() {
    @Override
    public void onItemLongClick(RecyclerView.ViewHolder viewHolder, int position) {
        // do your thing
    }
});
```