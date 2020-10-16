# Vision
The Cassette Player is a music player designed to mimic the cassette player experience back in our parent's times. The player is implemented using a cassette image. With a file exchanging function to represent the cassette exchanging experience in real life. The project is divided into three components: Music Player, HTTP server and UI. Since mp3 file sharing is considered an immoral action, we have to switch the file exchange into "Black Market" exchanging system. And since no Black Market is running under daylight, another layout of the ticket is added to allow the others to enter the "Black Market". 

# Components
## music player

>* The music player uses the built-in media player. It provides functions like playing, pausing, previous and next. It is registered as Service so the music can be played in the background. The services are initialized with the location of files. The player will be reset each time when switching songs. 

## HTTP server
>* The file exchange function in the application is implemented through an HTTP server running on the cellphone. For the HTTP server implementation, NanoHTTPD module was integrated into the application.

## UI
>* The User Interface uses a FrameLayout to contains the Cassettes Image as Background and other LinearLayout on top of it, The Linear layout contains all buttons, includes the play/pause button, next track, previous track. Another button will lead the user to the black corner placed on the top right corner. 

# UI design
## Theme
We used a colour theme originally coming from a character of a game and was intended to use hip-hop style. But as the elements from another game are added, the style of the application was turned into cyberpunk which is not expected. But in the end, we found this style perfectly fit into our application. 
## Player UI
The UI of the music player is taken from an existing application and only photoshopped into the theme that in our mind since there is no Visual Designer in the team. 
## Ticket
We mimicked the layout of the ticket from a game. The Barcode was implemented using another module ZXing. Easter Egg: Scan the barcode, we encoded some information in them. 

# UML
![UML](https://github.com/yuae3604/cassette-player/blob/master/presentation/UML.png)

# Modules Used 
* [NanoHTTPD](https://github.com/NanoHttpd/nanohttpd)<br>
* [ZXing(Zebra Crossing)](https://github.com/zxing/zxing)

# UI Design Source
* [Cytus2](https://www.rayark.com/g/cytus2/)<br>
* [Arknights](https://www.arknights.global/)
