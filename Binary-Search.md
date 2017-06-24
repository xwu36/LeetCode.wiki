# Binary Search
> We basically ignore half of the elements just after one comparison.
> Compare x with the middle element.
> If x matches with middle element, we return the mid index.
> Else If x is greater than the mid element, then x can only lie in right half subarray after the mid element. So we recur for right half.
> Else (x is smaller) recur for the left half.

Regular Binary Search:
return the index of the target number in a array, if there is no such a number, return -1;

`public class HelloWorld {
    /**
    * 输出一行字符串“Hello World!”
    * @param args
    */
    public static void main(String[] args) {
    System.out.println("Hello World!");
    }
}`
