# Introduction

This project looks at making sit-ups more fun to do.  Typically sit-ups are a boring part of a typical workout, but with this system they are more entertaining.  The system works by getting the user to do different types of crunches based on which LED is lit up on the system.  The user then interacts with the button on each side of them to move on to the next crunch.  The current game is time based where they only have two seconds for each rep.  If the rep times out, the user does not get the score.  The game is finished after 10 sit-ups but this can be changed in the code.  The code then reports the final score for the user along with a percentage of correct attempts.  Refer to the video below to see what the system looks like.

# Implementation

The project makes use of buttons and LEDs to indicate and interact with the user.  Three boards are placed around the user which indicate which way they should move.  These are wired back to the Arduino and the code then looks for what button is pushed and compares it to what button it expects.  If the correct button is pushed, the number of correct attempts increases.  If the user pushes the wrong button, the correct attempt is not increased.  The next rep type is then displayed regardless if the user was right or wrong on the previous attempt.  There is also a timeout after 2 seconds for each rep making sure the user has to make an attempt within a certain amount of time.  This time attack method would push the user to keep doing reps making for a more entertaining game.

# Results

Doing sit-ups is something a lot of people typically do not look forward to.  With this system they are able to challenge themselves to better their previous scores and push themselves to do more reps.  If this system were to be further developed, it would be nice to have a screen to see results without having to refer to the serial monitor.  Also it would be nice to have some type of distance sensor to interact with instead of buttons.  This would allow the user to just have to get close to the sensor instead of having to push it.  The video below demonstrates the system through a few different types of attempts.

[Demonstration](https://youtu.be/nmKXInDZ9xQ)

