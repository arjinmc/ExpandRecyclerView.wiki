A adapter extends RecyclerView.Adapter and has two contructors.viewType>=0.  
继承RecyclerView.Adapter的adapter，有两个构造方法。viewType>=0.

## SingleType(单一类型)
* RecyclerViewAdapter(Context context, List<E> dataList, @LayoutRes int layoutId, RecyclerViewSingleTypeProcessor singleTypeProcessor) 

```code
RecyclerViewAdapter adapter = new RecyclerViewAdapter<>(this, Arrays.asList(titles)
    , R.layout.item_main_list
    , new RecyclerViewSingleTypeProcessor<String>() {
        @Override
        public void onBindViewHolder(RecyclerViewViewHolder holder, final int position, String str) {
            TextView textView = holder.getView(R.id.tv_content);
            textView.setText(str);
        }

    });
```

## MultipleType（多种类型)
* RecyclerViewAdapter(Context context, List<E> dataList, @LayoutRes int[] typeLayoutIds, RecyclerViewMultipleTypeProcessor<E> multipleTypeProcessor)
```code
mAdapter = new RecyclerViewAdapter<>(this, mDataList
    , new int[]{R.layout.item_list_type0, R.layout.item_list_type1}
    , new RecyclerViewMultipleTypeProcessor<Car>() {

        @Override
        public void onBindViewHolder(RecyclerViewViewHolder holder, int position, Car object) {
            if(getItemViewType(position) == 0) {
                TextView textView = holder.getView(R.id.tv_content);
                textView.setText(object.getBrand() + "/" + object.getTypeName());
            }else{

            }
        }

        @Override
        public int getItemViewType(int position) {
            //define two viewTypes
            if (position % 2 == 0)
                return 1;
            return 0;
        }
    });
```