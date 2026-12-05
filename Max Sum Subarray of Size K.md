## 01. Max Sum Subarray of Size K

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/max-sum-subarray-of-size-k5313/1)

### Problem Description

**Task:** Given an array of integers arr[] and a number k. Return the maximum sum of a subarray of size k.Note: A subarray is a contiguous part of any given array.Examples:Input: arr[] = [100, 200, 300, 400], k = 2

#### Examples

##### Example 1

- **Output:**
```text
400
```
- **Explanation:** arr_3 = 400, which is maximum.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (3)

#### Solution 1 (C++)

- **Submitted:** 2026-12-05 14:53:50
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int maxSubarraySum(vector<int>& arr, int k) {
        // code here
        int n=arr.size();
        int i=0,j=0,sum=0,maxi=0;
        while(j<n){
            sum+=arr[j];
            if(j-i+1==k){
                maxi=max(maxi,sum);
                sum-=arr[i];
                i++;
            }
            j++;
        }
        return maxi;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2024-09-25 11:37:24
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution{   
public:
    long maximumSumSubarray(int K, vector<int> &arr , int N){
        // code here 
        long sum=0;
        long maxi=0;
        int i=0;
        int j=0;
        
        while(j<N){
            sum+=arr[j];
            if(j-i+1==K){
                maxi=max(maxi,sum);
                sum-=arr[i];
                i++;
            }
            j++;
        }
        return maxi;
    }
};
```

#### Solution 3 (C++)

- **Submitted:** 2024-03-04 18:11:34
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution{   
public:
    long maximumSumSubarray(int k, vector<int> &arr , int N){
        // code here 
        long sum=0;
        int i=0,j=0;
        long ans=INT_MIN;
        while(j<N){
            sum += arr[j];
            if(j-i+1<k){
                j++;
            }
            else if(j-i+1==k){
                ans = max(ans,sum);
                sum -= arr[i];
                j++;
                i++;
            }
        }
        return ans;
    }
};
```

*Generated on: 12/5/2026, 2:54:06 PM*