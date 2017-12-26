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