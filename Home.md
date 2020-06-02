# Weekly Report of Week13
## Team member 17205937 Guo Boxuan
### Done & Problem
Last week, My work is to draw some new pictures for blocks that first time appear in the diagram. That include merged blocks and new come out blocks. Also I improved our user interface, I made a main menu at the begin of the game, also add "score" in front of our score Textview.

## Team member 17205960 Ma Ting
### Done & Problem
Last week, my work is to follow the teacher's advice, my groupmate draw some new pictures and I made them can be show when blocks are first time come out. For example, if there are 2 "2"blocks merged, the new "4" block will have a teg "merged" on it. Also a "new" tag will be show on the new blocks.
But the problem is that when users slide the screen but the operation did not change the diagram, all tegs before will disappear. This is because our program think there are nothing new in that operation.

### plan
We plan to finish our project this week, hand in our project on github.





#Weekly Report of Week12
## Team member 17205937 Guo Boxuan
### Done & Problem
Last week we put most of our attention on the animation. I tried modify the method that I wrote but the truth is nothing changed. In normal circumstances, the translation method of canvas can achieve the animation and it did, but it was not what we wanted. If the calling of translation mehtod is separate and has a unchangable value, it can animate as we designed. Once we call it inside another method or function the animation was gone. If it is called inside the movement method, it would even crush which made me feel like hands tied.

## Team member 17205960 Ma Ting
### Done
In the last week, I tried to break the movement of blocks aparts and refresh the page a few times in a few seconds, but it came out as if nothing happened. We want to make some animation, because the game needs it, if there is no animation, it's quite hard to understand the rule of this game and hard to tell is new one or the original one.

###Plan
We will try our best to make animation but if we can't we will do as the advice that was given in report meeting, use pic of text to help gamer understand.


# Weekly Report of Week11
## Team member 17205937 Guo Boxuan
### Done & Problem
In the last week, a new animation method was developed but a technical problem came out which was animation will not end the loop, once the dialog came out the app will crush. The situation was that if we set the moving block separately, the animation goes as good as we designed for the first place. However, if we win the game, the disigned dialog will come out, but the reality was that the dialog did come out but the page kept flashing and after a while the app just crushed.
### Plan
We've discussed, we decided that we do it on two ways. I'll do it on the basis of the method we had, and he will break the original move into pieces and do it part by part as time goes. Because one of our classmates had done a animation on Android before, we would ask him for some adivce and combine it with the code we have now, might can come up with a solution.

## Team member 17205960 Ma Ting
### Done
We developed the score board which can caculate the score and store the socre inside the database. Now score board is achieved and the game is more competitve. In our logical design, every time two blocks collide, the method of adding score will be called. Collides of block 2 will score 2, collides of block 4 will score 4, collides of block 8 will score 8 and so on.

### Plan
I will try to break the slide movement into parts. In my opinion, if I can make the moving into parts and the parts can transmit in a few milliseconds so that we can make it looks like an animation.

# Weekly Report of Week10
week10 is holiday and we all have holiday plan so we do not have time to do this project.
### Plan
add animation and score system, score system should can calculate the score of the player and if possible, it should store them so that players can check their highest score in the past.

# Weekly Report of Week9
## Team member 17205937 Guo Boxuan
### Done
In the last week, I add the judge game over method. When user merged an 2048, a win dialog will come out, and user can choose play the game again or exit our game. When the diagram is filled with numbers and no operate can be done next, a fail dialog will come out, similarly, users can choose start a new game or exit the game. I also tried to add animation on our game, but it still have problems.
### Problems
We still do not know how to add animation, we have two plan now, but neither of them have been done.
### Plan
add animation and score system, score system should can calculate the score of the player and if possible, it should store them so that players can check their highest score in the past.

## Team member 17205960 Ma Ting
### Done
In the last week, my work is to complete the add number method and make it more interesting. Now our game will not only add 2 in the diagram but also add 4. The rate should be 4:1. That means there are 20% probability add a 4. What is more, I change the condition of add numbers. Now only after there are numbers merged or moved, a new number will come out. I tried another method to add animation. I want to interruput the move method to make it looks like an animation. Because at the start time, we made some mistakes and it will be hard for us to add animation normally.
### Problems
We still do not know how to add animation, we have two plan now, but neither of them have been done.
### Plan
add animation and score system, score system should can calculate the score of the player and if possible, it should store them so that players can check their highest score in the past.


# Weekly Report of Week8
## Team member 17205937 Guo Boxuan
### Done
In the last week, my work is to make numbers in 2D array can correctly showed on the correct location. When player slide the screen, the numbers' location will change and I successfully refresh the screen. I located each number by its coordinate in our 2D array, so that when the 2D array changed, numbers will change also.
### Problems
We want to add animation in our game when a new number came out, and when two numbers were merge. But we do not know how to add an animation to a bitmap because we use bitmap to store out Image.
### Plan
We plan to finish the judge method which is used to judge whether the game is over. Also we plan to add another game model such as endless model which allows players can merge biggger number. We will also try to learn how to add animation in our game.

## Team member 17205960 Ma Ting
### Done
In the last week, my work is to finish merge method. When players slide the screen, this method will judge how to merge same numbers, and how to move all numbers on screen. The biggest bug I fixed is recorded in Issues. This method need to solve many problems. For example, when 2.2.2.2 is in the same line, when slide to left, we want 4.4 instead of 2.4.2 and 8.
### Problems
We want to add animation in our game when a new number came out, and when two numbers were merge. But we do not know how to add an animation to a bitmap because we use bitmap to store out Image.
### Plan
We plan to finish the judge method which is used to judge whether the game is over. Also we plan to add another game model such as endless model which allows players can merge biggger number. We will also try to learn how to add animation in our game.


# Weekly Report of Week7
## Team member 17205937 Guo Boxuan
### Done
In the last week I wrote the block class and made our block can show the picture we chose before. I also tried to make our grid view can show our blocks. We changed our plan because I wrote a gridvview which is a table in fact. So we can not use block class any more, we can direct show the number on the table instead of show a block. This week I tried to make the number can show on the table correctly.
### Problems
We do not decide how to refresh our gameview so that more numbers can show on screen when users slide the screen
### Plan
We plan to write the logic which determines lose or win and when new block come out. Also complete the show code to make numbers can show on screen on the suitable place correctly.

## Team member 17205960 Ma Ting
### Done
In the last week I wrote the method which can judge which direction that user slide. I also write a method to find all empty blocks on screen. I wrote a 2-D array to store all numbers on the screen, and a method which can find the empty place in this array. If the place is empty, that place should stores a number 0, we will only show the number which is larger than 0.
### Problems
We do not decide how to refresh our gameview so that more numbers can show on screen when users slide the screen
### Plan
We plan to write the logic which determines lose or win and when new block come out.Also complete the show code to make numbers can show on screen on the suitable place correctly.

# Weekly Report of Week6
## Team member 17205937 Guo Boxuan
### Done
In the last week I fixed the bugs of using github and finished the basic code of visual grid and all the design of picture of block that will be used.

### Problems
We have not met problmes yet

### Plan
We plan to write the logic which determines lose or win and when new block come out.

## Team member 17205960 Ma Ting
### Done
Teached the other teammate how to use github and fixed all the bugs we had. Meanwhile, I started to do block coding

### Problems
We have not met problems yet

### Plan
We plan to write the logic which determines lose or win and when new block come out.



# Weekly Report of Week5
##  Team member 17205937 Guo Boxuan
###  Done
In the last week we decide to use android studio to write our game: 2048. we also create our project on github and learned how to use it.
### Problems
We have not met problmes yet
### plan
We plan to write our project together in every Friday afternoon, in the next week I will begin to finish the fundamental class.
## team member 17205960 Ma Ting
### Done
In the last week, we decide to use android studio to write our game: 2048. we also create our project on github and learned how to use it.
### Problems
We have not met problems yet
### Plan
We plan to write our project together in every Friday afternoon, in the next week I will begin to finish game logical. and as our plan, we should finish the game logical in next week