Welcome to the CS5551_SANTOSHGANDHIDIDDI_LAB8 wiki!
class id:12

The assignment states
Using Node.js Express Framework, the below tasks are achieved.

1. Create a Private REST service that is Mashup of at least two public REST services.
2. Use this private web service in your web/mobile/hybrid application
3. Try to use a different web service and create some good use case
4. Application should have good UI/UX.

The API's used are Alchemy data and Spotify. In if the user logs in he is redirected to the home page where he can use both the APIs' which can be used parallelly where the searched word derives both songs using spotify API and also fetches related news in a text viewer below. So, below are the images of UI and JSON scripts and also code.

The Server.js starts running as below
![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB8/blob/master/Documentation/Start%20Server.jpg?raw=true)

The client.js handles the callback responses as below:
![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB8/blob/master/Documentation/Client%20Index.jpg?raw=true)

The login page of the application is as follows:
![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB8/blob/master/Documentation/Home.jpg?raw=true)

If the user logs in correctly he is redirected to the Home page which is as below with a search box and a search button which uses both the API's.
![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB8/blob/master/Documentation/Spotify%20Home.jpg?raw=true)

Alchemy API in code
![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB8/blob/master/Documentation/AlchemyJSON%20Code.jpg?raw=true)

JSON Output for the word search 'India':
![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB8/blob/master/Documentation/JSONParser.jpg?raw=true)

Word Search to get top News from Alchemy API which can be shown as in the below screenshot where the news for the related word is shown:
![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB8/blob/master/Documentation/News%20Alchemy.jpg?raw=true)

Spotify API invocation from Private Rest:
![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB8/blob/master/Documentation/Spotify%20JSON%20Parser.jpg?raw=true)

Json output for gthe Spotify API:
![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB8/blob/master/Documentation/Spotify%20JSON%20Parser2.jpg?raw=true)

Songs displayed by using spotify API in the Home page:
https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB8/blob/master/Documentation/Spotify%20Results.jpg?raw=true

To display the specified songs tracks a user can login to spotify and retrieve his playlists:
![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB8/blob/master/Documentation/Spotify%20Playlist%20Add.jpg?raw=true)

![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB8/blob/master/Documentation/Spotify%20Login.jpg?raw=true)

![](https://github.com/dsantosh1111/CS5551_SANTOSHGANDHIDIDDI_LAB8/blob/master/Documentation/Spotify%20playlist.jpg?raw=true)