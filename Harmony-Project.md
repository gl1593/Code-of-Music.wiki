p5: https://editor.p5js.org/shb05222/present/4sAs_f4w8

### Concept

![](https://github.com/gl1593/Code-of-Music/blob/master/WeChat%20Image_20200503161359.jpg) <br>
The original idea was to divide the screen into three parts, and have three draggable faces changing the tone of one note of a harmony. When the resulting harmony is consonance, the faces would be smiling and the background would be cheerful color, but if it is dissonance, the faces would be frowning and the background color would be lower in brightness.
<br> However, such feedback can be interpreted as only a consonance as a good harmony when even the dissonances can be useful in melody making. Therefore the idea changed into more focus on the exploration of harmony with visual assistance.

### Music & Design Decisions
![](https://github.com/gl1593/Code-of-Music/blob/master/1.png)
The background is divided into seven parts with each colored section representing one note. The scale is set to the basic major chord to embody the cheerfulness of the faces. Each face has a beginning note and they are colored same as their beginning note, which creates a nice visual harmony when moved to other notes. Moving a face on the x-axis changes the note, and on the y-axis changes the volume of each voice. Originally I used a polysynth to create the harmony, but it is not possible to individually control the volume of each voice, so now it is several synths controlled separately. I restricted the user's options by having an unchangeable base note (black circle) at the beginning. Having four voices also creates richer harmony. Although it cannot be dragged, it is still interactive through serving as the start / stop button for the music. 

### Challenges / Further Development
I planned to make the lines of the faces to vibrate in different speed depending on the frequency of the note like the oscillator visualization example we worked in class, but did not managed to make it work. I want to include more indication of change either in expressions of the faces or the colors to have more variety in visual transition. I also want to include options to have different effects for each voices to see how different sounds create a harmony. The synth loop stops at certain points although the loop is supposed to be continuing infinitely, which is another thing I would like to update in the future.
