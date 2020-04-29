![](https://github.com/gl1593/Code-of-Music/blob/master/1.png)
Same as we tried "" to indicate an empty note, I tried to use a null to represent the empty note. It did not work, only repeated the last note (B3).
<br>
<br>


![](https://github.com/gl1593/Code-of-Music/blob/master/2.png)
Then, on a midi scale, -1 would be a rest but we are not using a midi note here, so I tried 0 and it worked! I tried it with -1 or numbers higher than 0 but then only the first three notes play or results in a long pause.