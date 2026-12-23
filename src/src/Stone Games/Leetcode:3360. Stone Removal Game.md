Alice and Bob are playing a game where they take turns removing stones from a pile, with Alice going first.

Alice starts by removing exactly 10 stones on her first turn.
For each subsequent turn, each player removes exactly 1 fewer stone than the previous opponent.
The player who cannot make a move loses the game.

Given a positive integer n, representing the initial total number of stones in the pile, return true if Alice wins the game and false otherwise.

 

Example 1:

Input: n = 12

Output: true

Explanation:

Alice removes 10 stones on her first turn, leaving 2 stones for Bob.
Bob cannot remove 9 stones, so Alice wins.

```java
class Solution {
    public boolean canAliceWin(int n) {
        int alice =10;
        int remove=0;
        boolean flag=false;
        while(!flag){
            if(n<alice-remove){
                flag=true;
                break;
            }
            n-=(alice-remove);
            remove++;
                       
        }
        return remove%2!=0?true:false;
    }
}
```
