Welcome to the Hi-low-project wiki!

This project is based on a high-low card game. A card is displayed on the screen, then the user has the option to choose a button to select whether the next card will be higher or lower than the current card presented. Incorrect guesses end the round.

The game uses a standard deck of cards. There are 52 cards, broken down into four suits (Aces, Spades, Clubs, and Diamonds). Each suit has 13 cards; aces are worth 1, number cards are 2-10, and face cards are 11-13 (Jack, Queen, and King, respectively). The game only uses the cards once, so as the user plays, they will not see the same card again for future guesses. If the current card matches the same rank as the guessed card, the game continues, and the score stays the same.

We created files to outline the key functions of our game – organized suit and rank for all 52 cards in a standard deck, display pixel images for the card, font, background, and current score, and run card comparisons in accordance with the user inputs through the buttons on an FPGA. Altogether, this project was made up of eight total Verilog files. 

Our Flow summary includes 0 bits of memory, 499 registers, 782 logic utilization, and 82 pins. We originally had the deck and the shuffler in two different files, but we later combined them. 

This High-Low card game was made for a project in the Miami University ECE 287 course. All of the code was done using Verilog, and we ran our code on the DE1-SoC FPGA Board.

If we were to expand more on this project, we would have create have added more feature. Some feature could include a start screen for the user which would have the title and instructions and a more developed shuffler to get even closer to true randomness. 


Project Demo: https://youtu.be/wzlb2coeJgo?si=xsBZS7LW3kLZxdrr

Citations for which design elements are borrowed from others in and out of the class:

-Google Gemini: We used Google Gemini to assist on hard-encoding the playing cards, writing/expanding on our font module, adapting the VGA driver from Dr. Jamieson, and working out time bugs in our FSM module's clock.

-Fisher-Yates Shuffle: https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle

-Peter Jamieson’s VGA driver and driver memory ~ Adaptation by Peter Jamieson for DE2-115 from https://projectf.io/posts/fpga-graphics/