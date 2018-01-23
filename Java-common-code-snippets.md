
## type convesion
```
### int to string
String str = Integer.toString(123);
# or
String str = String.valueOf(123);

# string to int
int num = Integer.parseInt("123");
```

```
Integer[] arr = new Integer[]{1, 2, 3};
List<Integer> list = new ArrayList(Arrays.asList(arr));
```

## HashMap
```
## increase map value by 1 without checking key existence
map.put(key, map.getOrDefault(key, 0) + 1);