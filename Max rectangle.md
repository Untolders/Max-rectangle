You are given a 2D binary matrix mat[ ][ ], where each cell contains either 0 or 1. Your task is to find the maximum area of a rectangle that can be formed using only 1's within the matrix.

Examples:
```
Input: mat[][] = [[0, 1, 1, 0],
                [1, 1, 1, 1],
                [1, 1, 1, 1],
                [1, 1, 0, 0]]
Output: 8
Explanation: The largest rectangle with only 1’s is from (1, 0) to (2, 3) which is
[1, 1, 1, 1]
[1, 1, 1, 1]
and area is 4 * 2 = 8.

```
```
Input: mat[][] = [[0, 1, 1],
                [1, 1, 1],
                [0, 1, 1]]
Output: 6
Explanation: The largest rectangle with only 1’s is from (0, 1) to (2, 2) which is
[1, 1]
[1, 1]
[1, 1]
and area is 2 * 3 = 6.
```
Constraints:
1 ≤ mat.size(), mat[0].size() ≤1000
0 ≤ mat[][] ≤1

```cpp
class Solution {
  public:
     vector<int> nextSmaller(int n, vector<int> &arr){
        vector<int> nsi(n, n);
        
        stack<int> st;
        for(int i=n-1;i>=0;i--){
            while((!st.empty()) && (arr[st.top()]>=arr[i]))
              st.pop();
            if(st.empty())
              nsi[i] = n;
            else
             nsi[i] = st.top();
            
            
            st.push(i); 
        }
        
        return nsi;
    }
    vector<int> prevSmaller(int n, vector<int> &arr){
        vector<int> psi(n, -1);
        
        stack<int> st;
        for(int i=0;i<n;i++){
            while((!st.empty()) && (arr[st.top()]>=arr[i]))
              st.pop();
            if(st.empty())
              psi[i] = -1;
            else
             psi[i] = st.top();
            
            
            st.push(i); 
        }
        
        return psi;
    }
  
    vector<int> findWidth(int n, vector<int> &arr){
        vector<int> nsi = nextSmaller(n, arr);
        vector<int> psi = prevSmaller(n, arr);
        
        vector<int> width(n, 0);
        for(int i=0;i<n;i++){
            width[i] = nsi[i] - psi[i] - 1;
        }
        return width;
    }
  
    int maxArea(vector<vector<int>> &mat) {
        // code here
        int n = mat.size();
        int m = mat[0].size();
        
        int ans = 0;
        
        vector<int> arr(m, 0);
        for(int i=0;i<n;i++){
            for(int j=0;j<m;j++){
                if(mat[i][j]==0)
                  arr[j] = 0;
                else
                  arr[j]++;
            }
            
            
            vector<int> width = findWidth(m, arr);
            
            for(int k=0;k<m;k++){
                ans = max(ans, width[k]*arr[k]);
            }
            
            
            
            
        }
        return ans;
    }
};
```
