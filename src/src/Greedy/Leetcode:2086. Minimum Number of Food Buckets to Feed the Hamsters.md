You are given a 0-indexed string hamsters where hamsters[i] is either:

'H' indicating that there is a hamster at index i, or'.' indicating that index i is empty.

You will add some number of food buckets at the empty indices in order to feed the hamsters. A hamster can be fed if there is at least one food bucket to its left or to its right. More formally, a hamster at index i can be fed if you place a food bucket at index i - 1 and/or at index i + 1.

Return the minimum number of food buckets you should place at empty indices to feed all the hamsters or -1 if it is impossible to feed all of them.

 

Example 1:
![](https://assets.leetcode.com/uploads/2022/11/01/example1.png)


Input: hamsters = "H..H"

Output: 2

Explanation: We place two food buckets at indices 1 and 2.

It can be shown that if we place only one food bucket, one of the hamsters will not be fed.

Example 2:
![](https://assets.leetcode.com/uploads/2022/11/01/example2.png)

Input: hamsters = ".H.H."

Output: 1

Explanation: We place one food bucket at index 2.

Example 3:

![](https://assets.leetcode.com/uploads/2022/11/01/example3.png)

Input: hamsters = ".HHH."

Output: -1

Explanation: If we place a food bucket at every empty index as shown, the hamster at index 2 will not be able to eat.
 

Constraints:

1 <= hamsters.length <= 10^5

hamsters[i] is either'H' or '.'.

```java
class Solution {

    public int solve(String hamsters) {
        int countFood = 0;
        int i=0;

        while (i < hamsters.length()) {
            if (hamsters.charAt(i) == 'H') {
                if (i+1<hamsters.length() && hamsters.charAt(i + 1) == '.') {//It is always better to place a bucket at index i + 1 because it can feed the next hamster as well.
                    countFood++;
                    i += 3;//after putting food at 'i+1' it can feed hamster at 'i' and 'i+2' if there is is any so we directly jump to 'i+3';
                } else if (i-1>=0 && hamsters.charAt(i - 1) == '.') {//if right side is blocked then put food on the left side
                    countFood++;
                    i++;
                } else {//if for any hamster we can't put food on either right side or left side then return -1;
                    return -1;
                }
            } else {
                i++;
            }
        }

        return countFood;
    }

    public int minimumBuckets(String hamsters) {
        return solve(hamsters);
    }
}

```
