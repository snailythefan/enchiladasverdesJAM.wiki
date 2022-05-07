Our Project is divided in 3 Scenes:

# Scene 1: The title screen
 ⁃    title screen with play button
    ⁃    Has instructions
    ⁃    Transitions to Scene 2

***


# Scene 2: The game
⁃    Has a 3 2 1 start counter before the Game actually starts
    ⁃    Sets counters to 0
    ⁃    Holds counter data for player 1 and player 2
    ⁃    Has a timer of 40 seconds that runs out
    ⁃    Screen is divided in 2 for player 1 and player 2
    ⁃    You can reuse player 1’s programming for player 2 (figure this out)
    ⁃    Ants have food. To pass to the next one, you have to click a key.
    ⁃    When key is clicked, counter gains +1.
    ⁃    Then an animation for the next one is triggered.
    ⁃    Next key shows a new key to press. (Randomized array?)
    ⁃    When next key is clicked, this repeats.
    ⁃    When Timer runs out, it displays a FINISHED animation
    ⁃    It also kills player input so they can’t keep clicking.
    ⁃    It saves the counters data and doesn’t destroy them when jumping into another scene.
    ⁃    Then it transitions to Scene 3

***


# Scene 3: The results screen
 ⁃    It calculates winners between player 1 and 2 using the saved counters.
    ⁃    It displays a win screen for player 1 or player 2.
    ⁃    It also has a play again button that LOADS you into scene 2.

***
