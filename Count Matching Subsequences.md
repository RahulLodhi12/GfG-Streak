## 01. Count Matching Subsequences

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/find-number-of-times-a-string-occurs-as-a-subsequence3020/1)

### Problem Description

**Task:** Given two strings, s1 and s2, count the number of subsequences of string s1 equal to string s2.
Return the total count modulo 10⁹+7.

#### Examples

##### Example 1

- **Input:**
```text
s1 = "geeksforgeeks", s2 = "gks"
```
- **Output:**
```text
4
```
- **Explanation:** We can pick characters from s1 as a subsequence from indices [0, 3, 4], [0, 3, 12], [0, 11, 12] and [8, 11, 12]. So total 4 subsequences of s1 that are equal to s2.

##### Example 2

- **Input:**
```text
s1 = "problemoftheday", s2 = "geek"Output: 0Explanation: No subsequence of string s1 is equal to string s2.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * m)
- **Expected Auxiliary Space Complexity:** O(n * m)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-04 21:38:05
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int mod=1e9+7;
    int dp[1001][1001];
    int countWays(string &s1, string &s2) {
      // code here
      int n = s1.length();
      int m = s2.length();
      memset(dp,-1,sizeof(dp));
      return solve(s1, s2, n, m)%mod;
    }
    int solve(string& s1, string& s2, int n, int m) {
      // base case
      if (m == 0) return 1;
      if (n == 0) return 0;
      
      //provide
      if(dp[n][m]!=-1) return dp[n][m]%mod;
      
      int res =  solve(s1, s2, n - 1, m)%mod;
      
      if (s1[n - 1] == s2[m - 1]) {
        res += solve(s1, s2, n - 1, m - 1)%mod;
      }
      
      return dp[n][m] = res%mod;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2024-05-30 22:02:19
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int mod = 1e9+7;
    int dp[501][501];
    int solve(int i, int j, string s1, string s2){
        if((i>=s1.length() && j>=s2.length()) || j>=s2.length()) return 1;
        
        if(i>=s1.length()) return 0;
        
        if(dp[i][j]!=-1) return dp[i][j];
        
        int take=0;
        int skip=0;
        if(s1[i]==s2[j]){
            take=solve(i+1,j+1,s1,s2)%mod;
        }
        skip=solve(i+1,j,s1,s2)%mod;
        
        return dp[i][j] = (take+skip)%mod;
    }
    int countWays(string s1, string s2) {
        // code here
        memset(dp,-1,sizeof(dp));
        return solve(0,0,s1,s2);
    }
};
```

*Generated on: 12/4/2026, 9:38:17 PM*