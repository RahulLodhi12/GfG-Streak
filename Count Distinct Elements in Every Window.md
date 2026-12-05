## 01. Count Distinct Elements in Every Window

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/count-distinct-elements-in-every-window/1)

### Problem Description

**Task:** Given an integer array arr[] and a number k. Find the count of distinct elements in every window of size k in the array.Examples:Input: arr[] = [1, 2, 1, 3, 4, 2, 3], k = 4

#### Examples

##### Example 1

- **Output:**
```text
[1, 1, 1]Explanation: Every window of size 3 in the array [1, 1, 1, 1, 1], contains only the element 1, so the number of distinct elements in each window is 1.
```
- **Explanation:** First window is [1, 2, 1, 3], count of distinct numbers is 3. Second window is [2, 1, 3, 4] count of distinct numbers is 4. Third window is [1, 3, 4, 2] count of distinct numbers is 4. Fourth window is [3, 4, 2, 3] count of distinct numbers is 3.Input: arr[] = [4, 1, 1], k = 2

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(k)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-05 17:22:33
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> countDistinct(vector<int> &nums, int k) {
        // code here
        int n=nums.size();
        int i=0,j=0;
        map<int,int> mpp;
        vector<int> res;
        while(j<n){
            mpp[nums[j]]++;
            if(j-i+1==k){
                res.push_back(mpp.size());
                mpp[nums[i]]--;
                if(mpp[nums[i]]==0) mpp.erase(nums[i]);
                i++;
            }
            j++;
        }
        return res;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2024-09-25 11:47:03
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution{
  public:
    vector <int> countDistinct (int a[], int n, int k)
    {
        //code here.
        vector<int> ans;
        int i=0;
        int j=0;
        unordered_map<int,int> mpp;
        
        while(j<n){
            mpp[a[j]]++;
            if(j-i+1==k){
                ans.push_back(mpp.size());
                mpp[a[i]]--;
                if(mpp[a[i]]==0){
                    mpp.erase(a[i]);
                }
                i++;
            }
            j++;
        }
        return ans;
        
    }
};
```

*Generated on: 12/5/2026, 5:22:50 PM*