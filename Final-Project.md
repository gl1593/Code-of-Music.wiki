My final project idea is to create a night sky. I borrowed from what I have already made for my previous projects but also developed it to something new. At a time of quarantine and social distancing, people are not able to go out as much. Fortunately, the decrease in contact with humans has allowed nature to recover some of its marvelous features. While referencing to a typical imagery of meditation and calmness with a person sitting in front of the sky full of stars, I wanted to dream of a time when the stars, lost in the bright lights of the city, are more common experiences for us. I wanted to deliver an experience that would be both calming our distress in this period and make us feel closer to nature which I am quite separated from.  <br>
<br>![](https://github.com/gl1593/Code-of-Music/blob/master/5406384-person-sky-moon-tree-silhouette-man-male-sunset-sunrise-outdoors-solitude-alone-nature-forest-woodland-view-colour-light-night-night-sky-public-domain-images.jpg)

***

<br>The general design is aiming for a quiet and peaceful night. On the bottom there are sliders that represents buildings of a city. The color of the night sky is chosen to seem to be an early night. Originally I used a gradient of dark blue and bright sky blue, but the animation for other elements did not work with it because it was only executed once. <br> <br> ![](https://github.com/gl1593/Code-of-Music/blob/master/gradient%20sky.png)
<br> The stars twinkle in the background to mimic the experience of a real night sky, but they do not have sound effects.

***

The project is divided into three sections. The first section is where the user sets the melody by moving the buildings. ![](https://github.com/gl1593/Code-of-Music/blob/master/1.png) <br> The height of the buildings decide a note from C4 to G4. By hovering over the building the user can listen to what note each building plays and adjust it as they like. The logics of this had been borrowed from my melody project when the user can hover over the branches of a tree to see what note to come next. The natural tendency to have the buildings in different height to create a city outline helps the melody to become diverse. 

The secon section is where the user decides the high hats. ![](https://github.com/gl1593/Code-of-Music/blob/master/2.png) <br> The high hats are represented by stars. They first appear inside the moon, and when the user drags it outside of the moon it changes its color to white. When the star is placed it returns a high hat as a immediate feedback telling user that a star is a high hat. The draggable feature of the stars was taken and adjusted from the draggable faces of my harmony project. The user can hover over the buildings and decide where to have a high hat. 

The third section returns the song created by the user and illustrates what night sky as a form of record of the song. ![](https://github.com/gl1593/Code-of-Music/blob/master/3.png) <br> This is the part where I had the most trouble trying to read the elements value and play a note accordingly. I ended up using the Tone.Pattern for the melody and a simple schedule repeat for the beat. There seems to be a delay when the beat is playing, which I want to update to be on the correct beat.

***

Further developments would definitely be adding more elements. I originally wanted to add a shooting star for a longer percussion sound, and another element for a harmony to the melody. I also wanted to change the durations of each note when played, but it kept getting errors or sounding awful. Having different durations for the notes will add more to the diversity of the music generated.
 