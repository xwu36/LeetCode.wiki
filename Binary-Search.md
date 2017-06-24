# Binary Search
> We basically ignore half of the elements just after one comparison.
> Compare x with the middle element.
> If x matches with middle element, we return the mid index.
> Else If x is greater than the mid element, then x can only lie in right half subarray after the mid element. So we recur for right half.
> Else (x is smaller) recur for the left half.

### 1. Regular Binary Search:

return the index of the target number in a sorted array, if there is no such a number, return -1;

input:
data = [1, 2, 3], 

key = 0, 1, 2, 3, 4

output:
res = -1, 0, 1, 2, -1
```
public int binarySearch(int[] data, int key) {
	int low = 0;
	int high = data.length - 1;      
	while(high >= low) {
		int middle = (low + high) / 2;
		if(data[middle] == key) {
			return middle;
		}
		if(data[middle] < key) {
			low = middle + 1;
		}
		if(data[middle] > key) {
			high = middle - 1;
		}
	}
	return -1;
}
```

### 2. Find the position
Find the right insert position for a number in a sorted array:

input:
data = [3, 4, 6], 

key = 0, 2, 3, 5, 8

output:
res = 0, 0, 1, 2, -1

explain: for key = 0, if it is inserted into the input array, it should be at the first position.


