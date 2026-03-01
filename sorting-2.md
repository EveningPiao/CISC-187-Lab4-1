1.  an array [3, 1, 4, 2]   
    Sorted Portion   Element to Insert   Comparisons (Avg)   Resulting Array  
         [3]               1                    1              [1, 3, 4, 2]  
       [1, 3]              4                    1              [1, 3, 4, 2]  
      [1, 3, 4]            2                    2              [1, 2, 3, 4]  
2.  
a. 10 (comps) + 10 (shifts)  
b. 9comps + 9shifts= 18operations; 7comps + 7shifts= 14operations;  
c. No  
3.  
a.O(n)  
b.  
```
#include <iostream>
#include <string>

bool containsX(const std::string& str) {
    for (int i = 0; i < str.length(); i++) {
        if (str[i] == 'X') {
            return true;
        }
    }
    return false;
}
```