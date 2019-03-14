## Usage

To this library to be usable inside a RecyclerView the ViewHolder needs to be a lifeCycleOwner.

### LifeCycleViewHolder
 This abstract class implements a LifeCycleOwner there are no need to implement any method in this class to use it.

#### Make sure you are using LifeCycleAdapter or LifeCycleListAdapter or this won't work


### LifeCycleAdapter

This abstract class calls the correct methods of the LifeCycleOwner

To use it it takes to types, the first one is the item type that will be used as your list, and second is the viewholder that must extends LifeCycleViewHolder

It also takes a AdapterViewModel as parameter for the constructor this view model will implement basic functions for the adapter.

you should not use the **onBindViewHolder** method, instead you will be forced to implement the **onBindViewHolderImpl** method, anything that was called in **onBindViewHolder** can be called in **onBindViewHolderImpl**. This is required because the adapter needs to call LifeCycleViewHolder to change its status

#### AdapterViewModel
1. getItemsCount: return the numbers of items to be displayed
2. getItemAtPosition: return the item at the position passed as a parameter
3. getViewType: return the view type for a position passed as a parameter

If you want to create a list of ViewModel as your dataset you can use the class **ChildViewModel**

The **ChildViewModel** just make the onCleared method as public, so just call it on the parent viewModel onCleared 
method.
### LifeCycleListAdapter

This abstract class calls the correct methods of the LifeCycleOwner

This can be used as an normal ListAdapter with one exception:<br>
You should not use the **onBindViewHolder** method, instead you will be forced to implement the **onBindViewHolderImpl** method, anything that was called in **onBindViewHolder** can be called in **onBindViewHolderImpl**. This is required because the adapter needs to call LifeCycleViewHolder to change its status