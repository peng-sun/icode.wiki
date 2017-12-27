https://www.pramp.com/challenge/AMypWAprdmUlaP2gPVLZ

Flatten a Dictionary
```
A dictionary is a type of data structure that is supported natively in all major interpreted languages such as JavaScript, Python, Ruby and PHP, where it’s known as an Object, Dictionary, Hash and Array, respectively. In simple terms, a dictionary is a collection of unique keys and their values. The values can typically be of any primitive type (i.e an integer, boolean, double, string etc) or other dictionaries (dictionaries can be nested). However, for this exercise assume that values are either an integer, a string or another dictionary.

Given a dictionary dict, write a function flattenDictionary that returns a flattened version of it .

If you’re using a compiled language such Java, C++, C#, Swift and Go, you may want to use a Map/Dictionary/Hash Table that maps strings (keys) to a generic type (e.g. Object in Java, AnyObject in Swift etc.) to allow nested dictionaries.

Example:

input:  dict = {
            "Key1" : "1",
            "Key2" : {
                "a" : "2",
                "b" : "3",
                "c" : {
                    "d" : "3",
                    "e" : "1"
                }
            }
        }

output: {
            "Key1" : "1",
            "Key2.a" : "2",
            "Key2.b" : "3",
            "Key2.c.d" : "3",
            "Key2.c.e" : "1"
        }
Important: when you concatenate keys, make sure to add the dot character between them. For instance concatenating Key2, c and d the result key would be Key2.c.d.

Constraints:

[time limit] 5000ms
[input] Dictionary dict
[output] Dictionary
```

## Hint
```
Flatten a Dictionary
If your peer cannot come up with a solution, ask them to analyze the input and see if they see a pattern.
If still no progress, try to direct them toward a recursive approach.
If your peer makes some progress with the recursive approach, and is stuck at some other point, try to give some hints regarding how keys of the dictionary could be manipulated.
Watch out of cases when the key is an empty string or null. For instance, the input dictionary itself isn’t associated with any key. In that
```

## Answer
A recursion is natural choice for this kind of problem. We iterate over the keys in dict and distinguish between two cases: If the value mapped to a key is a primitive, we take that key and simply concatenate it to the flattened key we created up to this point. We then map the resultant key to the value in the output dictionary. If the value is a dictionary, we do the same concatenation, but instead of mapping the result to the value in the output dictionary, we recurse on the value with the newly formed key.

Pseudocode:

```
function flattenDictionary(dict):
    flatDictionary = {}
    flattenDictionaryHelper("", dict, flatDictionary)

    return flatDictionary


function flattenDictionaryHelper(initialKey, dict, flatDictionary):
    for (key : dict.keyset()):
        value = dict.get(key)

        if (!isDictionary(value)): # the value is of a primitive type
            if (initialKey == null || initialKey == ""):
                flatDictionary.put(key, value)
            else:
                flatDictionary.put(initialKey + "." + key, value)
        else:
            if (initialKey == null || initialKey == "")
                flattenDictionaryHelper(key, value, flatDictionary)
            else:
                flattenDictionaryHelper(initialKey + "." + key, value, flatDictionary)
```
Time Complexity: O(N), where N is the number of keys in the input dictionary. We visit every key in dictionary only once, hence the linear time complexity.

Space Complexity: O(N) since the output dictionary is asymptotically as big as the input dictionary. We also store recursive calls in the execution stack which in the worst case scenario could be O(N), as well. The total is still O(N).

## Recursive solution
```
import java.io.*;
import java.util.*;

class Solution {

  static HashMap<String, String> flattenDictionary(HashMap<String, Object> dict) {
    // your code goes here
    
    HashMap<String, String> result = new HashMap<>();
    
    fdHelper("", dict, result);
    
    return result;
  }
  
  static void fdHelper(String k, Object v, HashMap<String, String> result) {
    
    if (!(v instanceof HashMap)) {
      result.put(k, v.toString());
      return;
    }
    
    else {
      Map<String, Object> m = (Map<String, Object>) v;
      for (String nk : m.keySet()) {
        
        String flattenKey = (k == "") ? nk : (k + "." +nk);
        fdHelper(flattenKey, m.get(nk), result);
      }
    }
  }

  public static void main(String[] args) {

  }

}
```
## Non-recursive solution
```
public class MyPair {
    String key;
    Object value;

    public MyPair(String key, Object value) {
        this.key = key;
        this.value = value;
    }
}

import java.io.*;
import java.util.*;

public class Solution {



    static HashMap<String, String> flattenDictionary(HashMap<String, Object> dict) {
        // your code goes here

        HashMap<String, String> result = new HashMap<>();

        Queue<MyPair> queue = new LinkedList<>();

        MyPair p = new MyPair("", dict);
        queue.offer(p);

        while (queue.size()>0) {
            MyPair e = queue.poll();
            String k = e.key;
            Map<String, Object> map = (Map<String, Object>) e.value;
            for (String ck : map.keySet()) {
                String flattenKey = (k=="") ? ck : k+"."+ck;
                if (!(map.get(ck) instanceof String)) {

                    queue.offer(new MyPair(flattenKey, map.get(ck)));
                }
                else {
                    result.put(flattenKey, (String) map.get(ck));
                }
            }

        }
        return result;
    }

    public static void main(String[] args) {

        HashMap<String,Object> map = new HashMap<>();

        HashMap<String,Object> map2 = new HashMap<>();

        HashMap<String,Object> map3 = new HashMap<>();

        map3.put("d", "3");
        map2.put("a", "2");
        map2.put("b", "3");
        map2.put("c", map3);

        map.put("key1", "1");
        map.put("key2", map2);

        System.out.println(flattenDictionary(map));

    }

}

```