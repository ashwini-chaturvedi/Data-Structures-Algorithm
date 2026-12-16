You are given an integer array nums of length n and an integer d.

A pair of indices (i, j) is valid if:

- 0 <= i < j < n

- j - i >= d

- The sum of digits of nums[i] equals the sum of digits of nums[j].
  
Return the number of valid pairs. 

Example 1:

Input: nums = [12,21,30,3], d = 1

Output: 6

Explanation:

The digit sums of the elements in nums are [3, 3, 3, 3].

A pair of indices (i, j) is valid if both elements have the same digit sum and j - i >= 1.

The valid pairs are:

For i = 0: (0, 1), (0, 2), (0, 3)


For i = 1: (1, 2), (1, 3)
For i = 2: (2, 3)
Therefore, the answer is 6.

# Solutions:
1. kisi pair of indices (only indices and elements on that indices matters) ke elements ka digit sum should follow some rules to become good pairs
 - if only indices matters then think of Two Pointer technique 
 - But sum of element's digits also matters and to find whether we have previously encountered those sum or not Use HashMap (like in Two Sum )
 - Store all the indices where this sum was there then,
 - just check for each element that current sum exist in the map or not 

# TLE
```java
class Solution {
    public long digitSum(int num){
        long sum=0;

        while(num>0){
            sum+=(num%10);
            num/=10;
        }

        return sum;
    }
    public long countPairs(int[] nums, int d) {
        Map<Long,List<Integer>> map=new HashMap<>();//map to store sum and all the indices where we have found this sum

        long count=0;
        
        for(int i=0;i<nums.length;i++){
            long sum=digitSum(nums[i]);
            if(!map.containsKey(sum)){
                map.put(sum,new ArrayList<>());
                
            }else{
                for(int idx:map.get(sum)){//TLE:if sum is present in the map then traverse all the indexes where this sum was occured and if we got difference b/w the indices j-i==d then increase the count
                    if(i-idx>=d){
                        count++;
                    }
                }
            }

            map.get(sum).add(i);

            
            
        }

        return count;
    }
}
```


# Optimized: Important: In our optimized solution, the map doesn't store the frequency of all previous occurrences. It stores only the frequency of indices satisfying j - i >= d.
- in TLE we used Map to store sum and all the indices where we got that sum but , here we will use map to store sum and count of occurences
- we have to keep in mind the j-i>= d formula , we can equate it to j<=i-d
- so we will first find sum of the digit at i-d index then only store them to the map not the current one but the i-d or jth index elements sum
- then we will check number of occurences of that element
- j=i-d wale index pe jo element rhega uska hi digit sum nikalenge and usko map me store krte rhenge , fir agr current digit ka sum map me kahi pe bhi h toh mtlb woh sum aaya hoga hence j is an eligible index for the relation j=i-d so utne occurences utha ke add krdenge count me 

```java
class Solution {
    public long digitSum(int num){
        long sum=0;

        while(num>0){
            sum+=(num%10);
            num/=10;
        }

        return sum;
    }
    public long countPairs(int[] nums, int d) {
        //similar approach to two sum
        Map<Long,Long> map=new HashMap<>();

        long count=0;
        
        for(int i=0;i<nums.length;i++){

            int idx=i-d;

            if(idx>=0){
                long sumIdx=digitSum(nums[idx]);
                map.put(sumIdx,map.getOrDefault(sumIdx,0L)+1);
            }

            long sum=digitSum(nums[i]);
            count+=map.getOrDefault(sum,0L);

        }

        return count;
    }
}
```
