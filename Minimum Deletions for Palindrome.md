## 01. Minimum Deletions for Palindrome

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-deletitions1648/1)

### Problem Description

**Task:** Given a string s, the task is to find minimum characters to be removed from the string so that the resultant string forms a palindrome. The order of characters should be maintained.

#### Examples

##### Example 1

- **Input:**
```text
s = "aebcbda"
```
- **Output:**
```text
2
```
- **Explanation:** Remove characters 'e' and 'd'.

##### Example 2

- **Input:**
```text
s = "geeksforgeeks"
```
- **Output:**
```text
8
```
- **Explanation:** To make "geeksforgeeks" a palindrome, the longest palindromic subsequence is "eefee" (length 5). The minimum deletions are:13 (length of s) - 5 = 8.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-01 21:31:42
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int dp[1001][1001];
    int minDeletions(string &s) {
        // code here
        string r = s;
        reverse(r.begin(),r.end());
        int n = s.length();
        int m = r.length();
        memset(dp,-1,sizeof(dp));
        int LCS = solve(s,r,n,m);
        return n-LCS;
    }
    int solve(string& s, string& r, int n, int m){
        //base case
        if(n==0 || m==0) return 0;
        
        //provide
        if(dp[n][m]!=-1) return dp[n][m];
        
        if(s[n-1]==r[m-1]){
            return dp[n][m] = 1 + solve(s,r,n-1,m-1);
        }
        
        int op1 = solve(s,r,n,m-1);
        int op2 = solve(s,r,n-1,m);
        
        return dp[n][m] = max(op1,op2);
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2023-11-19 19:53:50
- **Status:** Correct
- **Marks:** 2

```cpp
int dp[1001][1001];
int lcs(int n, int m, string s1, string s2){
    
    for(int i=0;i<=n;i++){
        for(int j=0;j<=m;j++){
            if(i==0 || j==0) dp[i][j] = 0;
        }
    }

    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            if(s1[i-1] == s2[j-1]) dp[i][j] = 1 + dp[i-1][j-1];
            else{
                dp[i][j] = max(dp[i][j-1], dp[i-1][j]);
            }
        }
    }

    return dp[n][m];
}

int minDeletions(string str, int n) { 
    //complete the function here 
    string t = str;
    reverse(t.begin(),t.end());
    
    memset(dp,-1,sizeof(dp));
    
    int lps = lcs(n,n,str,t);
    
    return n - lps;
}
```

*Generated on: 12/1/2026, 9:32:03 PM*