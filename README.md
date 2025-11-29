# Stack-Heap-Diagram
Stack-Heap Diagram fo using memory in code

The purpose of this exercise is to give you a deeper understanding of how memory works in Java.
Follow the code below and build a step-by-step Stack-Heap Diagram.
Doing this exercise, it is okay to omit intermediate states (like the states in expressions evaluation, system methods calls, and so on); however, make sure to note changes when named variables are created or user-defined methods are called.

public class Main {
    public static void main(String[] args) {
        String name = "Kevin";
        List<String> list = new ArrayList<>();
        int times = 10;
        System.out.println(times + fill(list, name + name, times));
    }
    public static int fill(Collection<String> collection, String str, int times){
        String shrunk = shrink(str);
        times = (times + shrunk.length()) / 2;
        for (int i = 0; i < times / 2; i++) {
            collection.add(shrunk);
        }
        return times;
    } 
    public static String shrink(String str){
        int newLength = str.length() / 2 + str.length() % 2;
        char[] chars = new char[newLength];
        for (int i = 0; i < str.length(); i+=2) {
            chars[i / 2] = str.charAt(i);
        }
        return new String(chars);
    }
}

## Step 1: Execute the main method
STACK (main frame)
+-----------------+
| args: null      |
| name: "Kevin"   | ----> HEAP: String "Kevin"
| list: #001      | ----> HEAP: ArrayList#001 []
| times: 10       |
+-----------------+

## Step 2: Call the fill method
STACK (fill frame)
+-----------------+
| collection: #001| ----> HEAP: ArrayList#001 []
| str: "KevinKevin"|----> HEAP: String "KevinKevin"
| times: 10       |
| shrunk: (null)  |
+-----------------+

STACK (main frame)
+-----------------+
| args: null      |
| name: "Kevin"   | ----> HEAP: String "Kevin"
| list: #001      | ----> HEAP: ArrayList#001 []
| times: 10       |
+-----------------+

## Step 3: Call the shrink method with fill
STACK (shrink frame)
+-----------------+
| str: "KevinKevin"|----> HEAP: String "KevinKevin"
| newLength: 5    |
| chars: #002     | ----> HEAP: char[]#002 [K, v, i, K, i]
| i: 0            |
+-----------------+

STACK (fill frame)
+-----------------+
| collection: #001| ----> HEAP: ArrayList#001 []
| str: "KevinKevin"|----> HEAP: String "KevinKevin"
| times: 10       |
| shrunk: (null)  |
+-----------------+

STACK (main frame)
+-----------------+
| args: null      |
| name: "Kevin"   | ----> HEAP: String "Kevin"
| list: #001      | ----> HEAP: ArrayList#001 []
| times: 10       |
+-----------------+

## Step 4: Return from shrink
STACK (fill frame)
+-----------------+
| collection: #001| ----> HEAP: ArrayList#001 []
| str: "KevinKevin"|----> HEAP: String "KevinKevin"
| times: 10       |
| shrunk: "KvKi"  | ----> HEAP: String "KvKi"
+-----------------+

STACK (main frame)
+-----------------+
| args: null      |
| name: "Kevin"   | ----> HEAP: String "Kevin"
| list: #001      | ----> HEAP: ArrayList#001 []
| times: 10       |
+-----------------+

## Step 5: Calculating times in fill
STACK (fill frame)
+-----------------+
| collection: #001| ----> HEAP: ArrayList#001 []
| str: "KevinKevin"|----> HEAP: String "KevinKevin"
| times: 7        |  // (10 + 4) / 2 = 7
| shrunk: "KvKi"  | ----> HEAP: String "KvKi"
| i: 0            |
+-----------------+

## Step 6: Execute the cycle in fill (first iteration)
STACK (fill frame)
+-----------------+
| collection: #001| ----> HEAP: ArrayList#001 ["KvKi"]
| str: "KevinKevin"|----> HEAP: String "KevinKevin"
| times: 7        |
| shrunk: "KvKi"  | ----> HEAP: String "KvKi"
| i: 0            |
+-----------------+

## Step 7: Execute the cycle in fill (second iteration)
STACK (fill frame)
+-----------------+
| collection: #001| ----> HEAP: ArrayList#001 ["KvKi", "KvKi"]
| str: "KevinKevin"|----> HEAP: String "KevinKevin"
| times: 7        |
| shrunk: "KvKi"  | ----> HEAP: String "KvKi"
| i: 1            |
+-----------------+

## Step 8: Execute the cycle in fill (third iteration)
STACK (fill frame)
+-----------------+
| collection: #001| ----> HEAP: ArrayList#001 ["KvKi", "KvKi", "KvKi"]
| str: "KevinKevin"|----> HEAP: String "KevinKevin"
| times: 7        |
| shrunk: "KvKi"  | ----> HEAP: String "KvKi"
| i: 2            |
+-----------------+

## Step 9: Return from fill to main
STACK (main frame)
+-----------------+
| args: null      |
| name: "Kevin"   | ----> HEAP: String "Kevin"
| list: #001      | ----> HEAP: ArrayList#001 ["KvKi", "KvKi", "KvKi"]
| times: 10       |
+-----------------+
 
## Step 10: Displaying the result

System.out.println(10 + 7); // Виведе "17"

## Final memory status:

STACK (main frame)
+-----------------+
| args: null      |
| name: "Kevin"   | ----> HEAP: String "Kevin"
| list: #001      | ----> HEAP: ArrayList#001 ["KvKi", "KvKi", "KvKi"]
| times: 10       |
+-----------------+

HEAP:
- String "Kevin"
- String "KevinKevin" 
- String "KvKi"
- ArrayList#001 ["KvKi", "KvKi", "KvKi"]
- char[]#002 [K, v, i, K, i] (може бути зібраний GC)


