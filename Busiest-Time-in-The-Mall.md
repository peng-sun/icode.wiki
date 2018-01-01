
```
import java.io.*;
import java.util.*;

class Solution {
	
  static int findBusiestPeriod(int[][] data) {
    // your code goes here
    
    // ---UNDERSTANDING---
    // input:
    // each row: int[]
    //  row[0] -- timestamp
    //  row[1] -- visitor count
    //  row[2] -- 0 (exit) or 1 (enter)
    // return the timestamp when the mall has most visitor count inside
      
    // ---ANALYSIS----
    /*         [ [1487799425, 14, 1], 
                 [1487799425, 4,  0],
                 [1487799425, 2,  0],
                 [1487800378, 10, 1],
                 [1487801478, 18, 0],
                 [1487801478, 18, 1],
                 [1487901013, 1,  0],
                 [1487901211, 7,  1],
                 [1487901211, 7,  0] ]
                
                count = 0
                maxCount = 0
                
                row:1
                    count+14=14
                row:2
                    count-4=10
                row:3
                    count-2=8
                    maxCount=8
                row:4
                    count+10=18
                    maxCount=18 
                row:5
                    count-18=0
                row:6
                    count+18=18
                    maxCount=18
                row:7
                    count-1=17
                    maxCount=18
                row:8
                    count+7=24
                    count-7=17
                    maxCount=18
      */
    
    int m = data.length;                                          // define an integer m to be the matrix row number 
    
    int count = 0;                                                // define an integer count to store the people number in the mall
    int max = 0;                                                  // define an integer max to store the maximum people number for a certain timestamp
    int ans=0;                                                    // define an integer ans to store the timestamp for returning result
    
    for (int i=0; i<m; i++) {                                     // start a for loop to go through the matrix row by row
      
      count += (data[i][2] == 1) ? data[i][1] : (- data[i][1]);   // for each row we'll check if it's a enter or exit, then add or decrease people number to count
     
      if (i<m-1 && data[i][0] == data[i+1][0]) {                  // after that, we check if the current row's timestampe is same as next row
        continue;                                                 // if it's same, we'll continue to next loop
      }
      
      if (count > max) {                                          // if it's different, we compare the count with maxCount 
        max = count;                                              // if it's greater than the maxCount, we'll replace maxCount with count and store the timestamp to ans 
        ans = data[i][0];
      }
      
    }                                                             // after the loop completes...
                                                                   
    return ans;
      
  }

  public static void main(String[] args) {

  }

}
```