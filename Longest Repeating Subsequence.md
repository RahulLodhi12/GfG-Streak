## 01. Longest Repeating Subsequence

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/longest-repeating-subsequence2004/1)

### Problem Description

**Task:** Given string str, find the length of the longest repeating subsequence such that it can be found twice in the given string.
The two identified subsequences A and B can use the same ith character from string s if and only if that ith character has different indices in A and B. For example, A = "xax" and B = "xax" then the index of the first "x" must be different in the original string for A and B.

#### Examples

##### Example 1

- **Input:**
```text
s = "axxzxy"
```
- **Output:**
```text
2
```
- **Explanation:** The given array with indexes looks like a x x z x y 0 1 2 3 4 5 The longest subsequence is "xx". It appears twice as explained below. subsequence A x x 0 1 < -- index of subsequence A ------ 1 2 < -- index of s subsequence B x x 0 1 < -- index of subsequence B ------ 2 4 < -- index of s We are able to use character 'x' (at index 2 in s) in both subsequences as it appears on index 1 in subsequence A and index 0 in subsequence B.

##### Example 2

- **Input:**
```text
s = "axxxy"
```
- **Output:**
```text
2
```
- **Explanation:** The given array with indexes looks like a x x x y 0 1 2 3 4 The longest subsequence is "xx". It appears twice as explained below. subsequence A x x 0 1 < -- index of subsequence A ------ 1 2 < -- index of s subsequence B x x 0 1 < -- index of subsequence B ------ 2 3 < -- index of s We are able to use character 'x' (at index 2 in s) in both subsequencesas it appears on index 1 in subsequence A and index 0 in subsequence B.

#### Constraints

- **1.** `1 <= s.size() <= 10³`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(n^2)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-02 23:06:27
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int dp[1001][1001];
    int longestRepSubseq(string &s) {
        // Code here
        int n=s.length();
        memset(dp,-1,sizeof(dp));
        return solve(s,s,n,n);
    }
    
    int solve(string& s1, string& s2, int n, int m){
        //base case
        if(n==0 || m==0) return 0;
        
        //provide
        if(dp[n][m]!=-1) return dp[n][m];
        
        if((n-1)!=(m-1) and s1[n-1]==s2[m-1]){ //Different indexes
            return 1 + solve(s1,s2,n-1,m-1);
        }
        
        int op1 = solve(s1,s2,n,m-1);
        int op2 = solve(s1,s2,n-1,m);
        
        return dp[n][m] = max(op1,op2);
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2023-11-18 02:51:23
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
	public:
	    int dp[1001][1001];
	    int solve(int n, int m, string s1, string s2){
	        
	        for(int i=0;i<=n;i++){
	            for(int j=0;j<=m;j++){
	                if(i==0 || j==0) dp[i][j] = 0;
	            }
	        }
	        
	        for(int i=1;i<=n;i++){
	            for(int j=1;j<=m;j++){
	                if(s1[i-1]==s2[j-1] && i!=j) dp[i][j] = 1 + dp[i-1][j-1];
	                else{
	                    dp[i][j] = max(dp[i][j-1],dp[i-1][j]);
	                }
	            }
	        }
	        
	        return dp[n][m];
	    }
	
		int LongestRepeatingSubsequence(string str){
		    // Code here
		    int n = str.length();
		    int ans = solve(n,n,str,str);
		    return ans;
		}

};
```

*Generated on: 12/2/2026, 11:06:44 PM*