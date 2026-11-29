## 01. Transform using Minimum Insert and Delete

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-number-of-deletions-and-insertions0209/1)

### Problem Description

**Task:** Given two strings s1 and s2. The task is to remove or insert the minimum number of characters from/in s1 to transform it into s2. It could be possible that the same character needs to be removed from one point of s1 and inserted into another point.Examples :Input: s1 = "heap", s2 = "pea"

#### Examples

##### Example 1

- **Output:**
```text
8
```
- **Explanation:** 8 deletions, i.e. remove all characters of the string "forgeeks".

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * m)
- **Expected Auxiliary Space Complexity:** O(n * m)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-11-29 21:21:05
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int dp[1001][1001];
    int minOperations(string &s1, string &s2) {
        // code here
        int n=s1.length();
        int m=s2.length();
        memset(dp,-1,sizeof(dp));
        int LCS = solve(s1,s2,n,m);
        int del = n-LCS;
        int ins = m-LCS;
        return del + ins;
    }
    
    int solve(string &s1, string &s2, int n, int m){
        //base case
        if(n==0 || m==0) return 0;
        
        
        //provide
        if(dp[n][m]!=-1) return dp[n][m];
        
        if(s1[n-1]==s2[m-1]){
            return dp[n][m] = 1 + solve(s1,s2,n-1,m-1);
        }
        
        int op1 = solve(s1,s2,n-1,m);
        int op2 = solve(s1,s2,n,m-1);
        
        return dp[n][m] = max(op1,op2);
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2024-09-03 23:42:49
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution{
		

	public:
	int dp[1001][1001];
	int solve(int i, int j, string& s1, string& s2, int n1, int n2)
	{
        //base cases
        if(i==n1 || j==n2) return 0;


        if(s1[i] == s2[j]) return 1 + solve(i+1,j+1,s1,s2,n1,n2);

        //provide
        if(dp[i][j] != -1) return dp[i][j];

        int op1 = solve(i,j+1,s1,s2,n1,n2);
        int op2 = solve(i+1,j,s1,s2,n1,n2);

        return dp[i][j] = max(op1,op2);
    }
	
	int minOperations(string s1, string s2) 
	{ 
	    // Your code goes here
	    memset(dp,-1,sizeof(dp));
	    int n1 = s1.length();
        int n2 = s2.length();
        int lcs = solve(0,0,s1,s2,n1,n2);
        int del = n1 - lcs;
        int ins = n2 - lcs;

        return del+ins;
	} 
};
```

*Generated on: 11/29/2026, 9:21:26 PM*