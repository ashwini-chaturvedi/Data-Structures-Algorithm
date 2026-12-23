# Question:

You are given an integer array nums.

A subsequence of nums is called good if the absolute difference between every pair of adjacent elements in the subsequence is a prime number.

In other words, if a subsequence is [nums[i1], nums[i2], ..., nums[ik]], where i1 < i2 < ... < ik, then abs(nums[ij] - nums[ij-1]) must be prime for every 2 <= j <= k.

A subsequence consisting of a single element is always considered good.

Return the length of the longest good subsequence of nums.

Note: Here, abs(x - y) represents the absolute difference between x and y.

 

Example 1:

Input: nums = [1,4,6,10]

Output: 3

Explanation:

One of the longest good subsequences of nums is [1, 4, 6].

The absolute differences between adjacent elements are abs(4 - 1) = 3 and abs(6 - 4) = 2. Both 3 and 2 are prime numbers.

Thus, the answer is 3.

# Solution:

1. Using Sieve of Eratosthenes to check if a number is prime or not in O(1) time
2. We have two options for every element
    - Skip it to get another element which may form Prime number
    - take it if it along with previous Element forms a number that is prime.

```java
class Solution {
    //Using Sieve of Eratosthenes to get a number is prime or not in O(1) time.

    static final int n=10_000_000;
    static final boolean[] isPrime=new boolean[n+1];

    static{
        Arrays.fill(isPrime,true);

        isPrime[0]=false;
        isPrime[1]=false;

        for(int i=2;i*i<=n;i++){
            if(isPrime[i]){
                for(int j=i*i;j<=n;j+=i){
                    isPrime[j]=false;
                }
            }
        }
    }

    public boolean checkPrime(int num){
        if(num<0 || num>n) return false;

        return isPrime[num];
    }

    public int solve(int[] nums,int idx,int lastIdx,int[][] dp){
        if(idx>=nums.length) return 0;

        if(dp[idx][lastIdx+1]!=-1) return dp[idx][lastIdx+1];

        int skip=solve(nums,idx+1,lastIdx,dp);//Skip option
        int take=0;//Take Option
        if(lastIdx==-1){//if it is the first index/element then there is nothing to get difference hence consider it first.
            take=1+solve(nums,idx+1,idx,dp);
        }else{
            int diff=Math.abs(nums[lastIdx]-nums[idx]);

            if(checkPrime(diff)){//Check if the difference b/w the current element and last element is prime or not 
                take=1+solve(nums,idx+1,idx,dp);
            }
        }
        return dp[idx][lastIdx+1]=Math.max(take,skip);
    }
    public int longestGoodSubsequence(int[] nums) {
        int[][] dp=new int[nums.length+1][nums.length+1];
        for(int[] d:dp){
            Arrays.fill(d,-1);
        }
        return solve(nums,0,-1,dp);        
    }
}
```
