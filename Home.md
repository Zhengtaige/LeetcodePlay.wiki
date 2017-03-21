Welcome to the LeetcodePlay wiki!
Problem:62. Unique Paths
public class Solution {
    public static int uniquePaths(int m, int n) {
       int[][] path=new int[m][n];
       int i,j;
       for(i=0;i<m;i++)
    	   for(j=0;j<n;j++)
    		   path[i][j]=1;
       
       for(i=1;i<m;i++)
    	   for(j=1;j<n;j++)
    		   path[i][j]=path[i-1][j]+path[i][j-1];
    		   
        return path[m-1][n-1];
    }
}