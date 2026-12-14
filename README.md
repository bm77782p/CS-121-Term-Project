# CS-121-Term-Project
We're doing three-card poker yayyy

<img width="512" height="384" alt="image" src="https://github.com/user-attachments/assets/6758a86b-f340-4b59-b0c1-3273b8f17bbe" />

Three-card poker is played between a player and a dealer with a single standard 52-card deck. Like in normal poker, the player’s hand is compared to the dealer’s hand. The hand rankings for three-card poker are as follows (in order from best to worst): 

Straight Flush (three cards of sequential rank and the same suit) 
-Example: 5 of Hearts, 6 of Hearts, 7 of Hearts 

Three of a Kind (three cards of the same rank) 
-Example: 2 of Diamonds, 2 of Clubs, 2 of Spades 

Straight (three cards of sequential rank and mixed suits) 
-Example: 3 of Spades, 4 of Hearts, 5 of Diamonds 

Flush (three cards of the same suit, not in sequence) 
-Example: Jack of Clubs, 9 of Clubs, 4 of Clubs 

Pair (two cards of the same rank) 
-Example: 8 of Hearts, Queen of Diamonds, 8 of Spades 

To play, the player must place an ante bet (minimum 5 chips). Once the player places the ante, the dealer draws three cards face-down and the player is dealt three cards face-down. After looking at the three cards dealt, the player can choose to either fold or keep playing. If the player folds, they forfeit their ante and the game ends. If the player chooses to keep playing, they must put down a play bet equal to their ante. Once the bet is placed, the player can potentially win an ante bonus once the game ends (even if they lose) if their hand is either a straight (pays 1:1 on the ante), a three-of-a-kind (pays 4:1 on the ante), or a straight flush (pays 5:1 on the ante). After the play bet, the dealer must check their cards to see if they qualify. If their hand is not a pair or better and not at least queen-high (high card is at least queen or higher rank), the dealer folds and the player wins 1:1 on their ante bet (if the player bets 10 chips on the ante, they keep that 10 and win an additional 10 chips in profit), keeps their play bet, and gets their ante bonus if applicable.  

If the dealer’s hand qualifies, the player’s three cards are compared to the dealer’s three cards. If the player has a better hand than the dealer, the player wins 1:1 on their ante bet and play bet. If the dealer has a better hand, the player loses their bets. If none of the above hand ranking cases hold for either the player or the dealer, the hands will be compared based on high card. Whoever has the highest-ranking high card wins. If the player and the dealer have the same-ranking high card, then the second-highest cards will be compared. If those are the same rank, then the third-highest cards will be compared. If those are somehow the same rank, then the game is tied and the player retains their bets. 

The player also has the option to place an optional Pair Plus side bet at the start of the game, right after betting the ante. The minimum for this bet is also 5 chips if the player decides to place it. If a Pair Plus bet is placed, the player will win a certain amount on their bet at the end of the game (regardless of win or loss) if their hand is a pair or higher (1:1 for pair, 3:1 for flush, 6:1 for straight, 30:1 for three-of-a-kind, 40:1 for straight flush). If they don't have at least a pair, they lose the bet.