## 01. First Negative in Windows of Size K

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/first-negative-integer-in-every-window-of-size-k3345/1)

### Problem Description

**Task:** Given an array arr[] and a positive integer k, find the first negative integer for each and every window(contiguous subarray) of size k.Note: If a window does not contain a negative integer, then return 0 for that window.Examples:Input: arr[] = [-8, 2, 3, -6, 10] , k = 2

#### Examples

##### Example 1

- **Output:**
```text
[0, 0] Explanation:Window [12, 1, 3] No negative integers, output is 0. Window [1, 3, 5] No negative integers, output is 0.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(k)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-06 22:42:01
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> firstNegInt(vector<int>& nums, int k) {
        // code here
        int n=nums.size();
        int i=0,j=0;
        list<int> lst;
        vector<int> res;
        while(j<n){
            if(nums[j]<0){
                lst.push_back(nums[j]);
            }
            if(j-i+1==k){
                if(!lst.empty()) res.push_back(lst.front());
                else res.push_back(0);
                if(!lst.empty() and nums[i]==lst.front()){
                    lst.pop_front();
                }
                i++;
            }
            j++;
        }
        return res;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2024-09-25 12:31:31
- **Status:** Correct
- **Marks:** 4

```cpp
vector<long long> printFirstNegativeInteger(long long int arr[],
                                             long long int N, long long int K) {
                                                 list<long long int> l;
                                                 int i=0;
                                                 int j=0;
                                                 vector<long long> ans;
                                                 while(j<N){
                                                     if(arr[j]<0){
                                                         l.push_back(arr[j]);
                                                     }
                                                     if(j-i+1==K){
                                                        if(!l.empty()){
                                                            ans.push_back(l.front());
                                                        }
                                                        else if(l.empty()){
                                                            ans.push_back(0);
                                                        }
                                                        if(arr[i]==l.front()){
                                                            l.pop_front();
                                                        }
                                                        i++;
                                                     }
                                                     j++;
                                                 }
                                                 return ans;
 }
```

*Generated on: 12/6/2026, 10:42:37 PM*