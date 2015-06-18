#### Kelly Criterion Playing Cards
This script tests the results of the Kelly Criterion in a simple setting.
  
##### The Kelly Criterion:
The Kelly Criterion is a formula used to determine the optimal size of a series of bets.
In this example, the gambler would bet a percentage of his wealth each round equal to:  

f = 2*P - 1 , where P is the probability of winning if betting on the color with the most cards left in the deck.
  
##### The Playing Cards:
* The deck consists of 52 cards, with half being black and the other half red.  
* Each round, the gambler bets (or not) on the color of the card that will be drawn.  
* He can bet any amount to a maximum of his total remaining wealth, then draws a card.  
* If he wins, he earns an amount equal that how much he bet.  
* If he loses, he loses only the money he bet.  
  
##### The Game:
Based on the Kelly Criterion, the gambler will only bet if the probability of winning is better than 50-50. The higher the probability, the more of his total wealth he will gamble. Given $1,000 to start with, using Kelly's rule, the gambler should always earn $9,081.33 by the final draw.
  
##### The Results:
This script tests draws 42 and 52. The first number shows that there is actually randomness in the draws and amounts won/lost prior to the final draw. The second number shows that we always converge to the expected $9,081.33 on the final draw.

Using 10,000 Monte Carlo simulations, the histograms and quantiles of the results show that our results are as expected (though the histogram of draw 52 is misleading because there are differences on the order of approximately the 11th decimal place).
