#9/23/16:
Today I finally completed the HardwareTestingUI file using sketch.js.
The buttons seem to work for the most part, but I was not able to test the UI interaction with the hardware since there was no hardware available.
![](http://i.imgur.com/epf7woH.png)
![](http://i.imgur.com/DZzHgZf.png)
![](http://i.imgur.com/nY88HYV.png)
![](http://i.imgur.com/aema8ay.png)

#9/26/16:
Today I noticed that there was an issue with my buttons not popping back up after I clicked them.
I talked with Mr. Tran and he could not figure out the cause of the error either.
I messed around with the code and eventually discovered there is something wrong with my `changeState` but I don't know what the problem is and I don't know how to fix it.
![](http://i.imgur.com/ER1jtbv.png)
![](http://i.imgur.com/ZWerYMM.png)

#9/27/16:
Today, Nate immediately knew how to fix the button problam: add OFF to the states .comm file and then generate a new states.js file.
I did this and the buttons now work!