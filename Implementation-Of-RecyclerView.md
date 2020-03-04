## About
This page provides an overview of how `RecyclerView` is used in Apple Music Feed. For more information on the `RecyclerView` widget, visit the Android Developer's documentation on [creating a list with RecyclerView](https://developer.android.com/guide/topics/ui/layout/recyclerview)

**This wiki page is still a work in progress**

## Implementation
A RecyclerView is used to display a scrolling grid of album items in MainActivity. To do this, it requires two components:
1. An adapter
2. A layout manager

### The adapter
Android applications use adapters to establish a connection between data and View items. These adapters then use ViewHolders, which define the layout for an individual item within our RecyclerView grid.

We define our own adapter as a class `AlbumListAdapter` that subclasses `RecyclerView.Adapter`. The adapter then uses a ViewHolder `AlbumViewHolder`, which we define as an inner class within `AlbumListAdapter`, and subclasses `RecyclerView.ViewHolder`. These classes have the following signature:

```kotlin
// app/src/main/java/com/example/applemusicfeed/AlbumListAdapter.kt
class AlbumListAdapter(context: Context, albumList: List<Map<String, String>>) :
                                RecyclerView.Adapter<AlbumListAdapter.AlbumViewHolder>() {
    ...

    inner class AlbumViewHolder(itemView: View, adapter: AlbumListAdapter) :
                                            RecyclerView.ViewHolder(itemView) {
        ...
```

By subclassing `RecyclerView.Adapter`, we gain the ability to override methods that allow our `AlbumListAdapter` class to perform its main purpose: associate our data with the `RecyclerView`.
* `onCreateViewHolder()` - In this method, we inflate an `ItemView` using a layout we defined for an individual album grid item, use that `ItemView` to create an instance of our `AlbumViewHolder`, and pass that instance along to `onBindViewHolder()`.
* `onBindViewHolder()` - In this method lies logic responsible for associating individual album data with a `ViewHolder`, so that each grid item within the `RecyclerView` has album art, name, and artist properly displayed. Logic responsible for making the list interactive is also defined in this method. More on that can be found in the [Interactivity](https://github.com/coped/apple-music-feed/wiki/Interactivity) wiki page.



### The layout manager
The application uses `GridLayoutManager` as a layout manager for the `RecyclerView` to lay out our album items as a grid. More information on this implementation can be found in the Android Developer's documentation for [GridLayoutManager](https://developer.android.com/reference/kotlin/androidx/recyclerview/widget/GridLayoutManager).