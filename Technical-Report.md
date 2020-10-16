# Vision
The Cassette Player is a music player designed to mimic the cassette player experience. The player is implemented using a cassette image. With a file exchanging function to represent the cassette exchanging experience in real life. The project is divided into three components: Music Player, HTTP server and UI. Since mp3 file sharing is considered an immoral action, it is then changed to Black Market. And since no Black Market is running under daylight, another layout of entering ticket is added to allow the other side entering the file exchange function. 

# Components
## music player

>* The music player uses the built-in media player. It provides functions like playing, pausing, previous and next. It is registered as Service so the music can be played in the background. The services are initialized with the location of files. The player will be reset each time when switching songs. 

## HTTP server
>* The file exchange component in the application is implemented in HTTP server. The HTTP server is implemented using the NanoHTTPD modules. The specific response method is implemented according to the examples online. 

## UI
>* The User Interface uses a FrameLayout to contains the Cassettes Image as Background and other LinearLayout on top of it, The Linear layout contains all buttons, includes the play/pause button, next track, previous track. Another button will lead the user to the black corner placed on the top right corner. 

# UI design
## Theme
The theme is originally coming from a character of a game and intended to use hip-hop style. But as the elements from another game are added, the style of the application was turned into cyberpunk which is not expected.
## Player UI
The UI of the music player is taken from an existing application and only photoshopped into the theme that in our mind since there is no Visual Designer in the team. 
## Ticket
The ticket used ideas from a game. The barcode is added to encode the team's signature. 

# UML
![UML](https://github.com/yuae3604/cassette-player/blob/master/presentation/UML.png)

# Modules Used 
* [NanoHTTPD](https://github.com/NanoHttpd/nanohttpd)<br>
* [ZXing(Zebra Crossing)](https://github.com/zxing/zxing)

# UI Design Source
* [Cytus2](https://www.rayark.com/g/cytus2/)<br>
* [Arknights](https://www.arknights.global/)
