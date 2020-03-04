## About

This wiki page provides an overview on how the Apple Music Feed application fetches album data from Apple Music.

## Fetching and parsing
Apple Music Feed uses [Square's OkHttp](https://square.github.io/okhttp/) as an HTTP client to perform GET requests to, and receive JSON formatted responses from, the RSS Feed endpoint. The specific implementation can be found below:

```kotlin
// app/src/main/java/com.example.applemusicfeed/MainActivity.kt
private fun sendRequest(url: URL): String {
    val client = OkHttpClient()
    val request: Request = Request.Builder()
        .url(url)
        .build()
    val response: Response = client.newCall(request).execute()
    return response.body!!.string()
}
```

This `sendRequest()` function takes in a URL object that corresponds with the RSS Feed endpoint, builds a GET request for that endpoint, and returns the response as a string. Ideally, we would receive a response such as:

```bash
... "results":[{"artistName":"Justin Bieber","id":"1496639180","releaseDate":"2020-02-14","name":"Changes","kind":"album","copyright"...
```
... this response being a JSON-formatted string that contains all necessary information about the current top albums on Apple Music.

We then take this string, parse its contents into a more workable data type, and store our album data into a variable `mAlbumList` with this signature:
```kotlin
// app/src/main/java/com.example.applemusicfeed/MainActivity.kt
...
private lateinit var mAlbumList: List<Map<String, String>>
...
```

* **Note**: The function responsible for parsing the response can be found [here](https://github.com/coped/apple-music-feed/blob/ad2fe60f4d79f50f158dd1fde5c7ea890e63e355/app/src/main/java/com/example/applemusicfeed/MainActivity.kt#L26)

Our variable `mAlbumList` is a list of maps, where each element within the list is a map that corresponds to a specific album, and the key-value pairs within that map correspond to various attributes of that album. For visual:
```kotlin
fun printAlbumList() {
  println(mAlbumList)
}

/* 
[
  {
    artistName=Justin Bieber,
    id=1496639180,
    releaseDate=2020-02-14,
    name=Changes,
    copyright=℗ 2020 Def Jam Recordings, a division of UMG Recordings, Inc.,
    artworkUrl=https://is1-ssl.mzstatic.com/image/thumb/Music123/v4/49/c1/04/49c10497-421b-5480-0e88-2b1b9c7b038c/20UMGIM03126.rgb.jpg/200x200bb.png,
    genres=Pop, Music
  },
  {
    artistName=Lil Baby, 
    id=1499567361,
    ... 
*/
```

## Dealing with asynchronous requests
We define the logic responsible for performing asynchronous HTTP requests within an inner class `GetAlbums`, which subclasses `AsyncTask`. 
```kotlin
// app/src/main/java/com.example.applemusicfeed/MainActivity.kt
class MainActivity : AppCompatActivity() {
...
  private inner class GetAlbums : AsyncTask<String, Void, String>() {
  ...
```
By doing so, we can override functions provided to us from `AsyncTask` that allow us to defer network
requests to a background thread, so as to not block the main UI thread with *relatively* slow network operations, and keep the user experience fluid.

In our `GetAlbums` class, we implement three methods provided to us from `AsyncTask`:

1. `onPreExecute()` - Code defined here is invoked on the main thread before the asynchronous task.
2. `doInBackground()` - This is the asynchronous task. Code defined here is invoked on a background thread. The result of this step is passed as an argument to `onPostExecute()`.
3. `onPostExecute()` - Code defined here is invoked on the main thread only upon completion of the asynchronous task.

We use these three methods from `AsyncTask` to designate three main purposes to our `GetAlbums` class:

1. Show a loading message in a snackbar to let the user know something is happening in the background using `onPreExecute()`.
2. Fetch, parse, and store album data as a property of MainActivity (named `mAlbumList`) asynchronously using `doInBackground()`.
3. Use the newly available data in `mAlbumList` to build the view for MainActvity (or display an error message if anything went wrong) upon completion of the asynchronous task using `onPostExecute()`.

By implementing the `GetAlbums` class in this way, performing an asynchronous HTTP request and building a view for our MainActivity based upon the response is as easy as calling
```kotlin
GetAlbums().execute(topAlbumsUrl(explicit = false))
```
within the `onCreate()` method of MainActivity. 
* `topAlbumsUrl(explicit = false)` is a function that returns the correct RSS Feed endpoint for the top, non-explicit albums on Apple Music.
