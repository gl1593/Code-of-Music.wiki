### **Inspiration**
My inspiration was from [tree](https://editor.p5js.org/luisa/sketches/ryzA3rvpm) example we saw in class. I thought the branching out of the example is a good representation of probabilities, so I combined this with making Isorhythm with Markov Chain. 

### **Demo**
https://editor.p5js.org/shb05222/present/KW1-IAMkN

video: [https://vimeo.com/user96394711/review/404124309/900ea7cd63](https://vimeo.com/user96394711/review/404124309/900ea7cd63)

The user can hear the note by hovering the cursor over the box. They can compare which notes are more harmonious and can click on their preferred box. This will make the probability for these two notes to come together higher. The user chooses three times and in the last choice, the probability is set and the music plays. The resulting music is visually illustrated by lines, each note represented by different color and each duration represented by the length of the line. 

### **Design choices**
I wanted the user to be able to decide the probability of which note comes after previous one, and wanted to visualize it so that it is instinctively easy to understand. The original tree example was angled diagonally, but I wanted the interface to be clean and neat so changed the angle to 90 degrees. 

For the music choice, I really liked the idea of pentatonics which also allowed me to minimize the choices than having the full western scale. I chose **A4, C4, D4, E4, G4** five notes to make cheerful but also calming music. To fit the atmosphere of the music, the background was chosen to be cheerful red with darker shade. The squares are faded out white rather than full fill(255).

The music card is an extension from the rhythm project idea that music can be recorded in a card. The notes A4, C4, D4, E4, G4 are represented by colors #A597DB, #E6CA97, #E3AAAE, #D0F0AA, #9AE6DF with the colors getting brighter for higher notes. The length of the lines represent the duration(16n, 8n, 4n, 1m) of each note. I chose the shape as a line so that the sequence of notes can be seen compact. The lines alternate above and below the center line giving a sense of up and down like a heartbeat graph.

### **Challenges**
Understanding the tree example and modifying it was not easy. I ended up not using the recursive function, instead only borrowing how to draw a branch. 

Mapping the mouse over each box was also hard, and managing the variables changing by hovering or clicking. The branches were drawn when a certain box was clicked, but when the click was saved, it also affected the next click. When changing the probability, the click was initiating the change but then with every click, the previous changes would be repeated.

Originally, I wanted each note to represent different color, so that when there is music and its representation, the user can easily see the result of their choice. But it was hard to color each box separately while translating the canvas. So instead I made the boxes react with sound to indicate which note it represents. I would like to develop it to also have color.

### **Future Work**
The simple tree that I made was what I intended, but now seeing it as the only thing on screen it does seem a bit simple. I want to improve the visuals of the tree more. I would be adding colors to the boxes too as previously mentioned.

The user has control over the melody right now but no control over the duration. The duration run as I have set it. It would be interesting to make another tree or incorporate both into one tree.