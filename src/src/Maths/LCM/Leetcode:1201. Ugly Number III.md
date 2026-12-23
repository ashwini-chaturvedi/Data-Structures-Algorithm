An ugly number is a positive integer that is divisible by a, b, or c.

Given four integers n, a, b, and c, return the nth ugly number.

 

Example 1:

Input: n = 3, a = 2, b = 3, c = 5

Output: 4

Explanation: The ugly numbers are 2, 3, 4, 5, 6, 8, 9, 10... The 3rd is 4.

Example 2:

Input: n = 4, a = 2, b = 3, c = 4

Output: 6

Explanation: The ugly numbers are 2, 3, 4, 6, 8, 9, 10, 12... The 4th is 6.

Example 3:

Input: n = 5, a = 2, b = 11, c = 13

Output: 10

Explanation: The ugly numbers are 2, 4, 6, 8, 10, 11, 12, 13... The 5th is 10.

```java
class Solution {
     private long gcd(long a, long b) {
        while (b != 0) {
            long temp = b;
            b = a % b;
            a = temp;
        }
        return a;
    }

    private long lcm(long a, long b, long limit) {
        long g = gcd(a, b);
        long x = a / g;

        if (x > limit / b) {
            return limit + 1;
        }

        return x * b;
    }

    public long countUglyNumber(long a,long b,long c,long ab,long ac,long bc,long abc,long N){
        // n(A * B * C) = n(A) + n(B) + n(C) - n(A * B) - n(A * C) - n(B * C) + n(A * B * C)
        long count=N/a + N/b +N/c;

        long lcmABC= N/ab + N/ac + N/bc;

        long union=N/abc;

        return (count-lcmABC+union);
    }
    public int nthUglyNumber(int n, int a, int b, int c) {
        long low=1;
        long high = 2_000_000_000L;

        //Mathematical relationship 
        long ab = lcm(a, b, high);
        long ac = lcm(a, c, high);
        long bc = lcm(b, c, high);
        long abc = lcm(ab, c, high);

        

        long result=(long)1e9;

        while(low<=high){
            long mid=low+(high-low)/2;

            if(countUglyNumber(a,b,c,ab,ac,bc,abc,mid)>=n){
                result=mid;
                high=mid-1;
            }else{
                low=mid+1;
            }
        }

        return (int)result;

    }
}
```
