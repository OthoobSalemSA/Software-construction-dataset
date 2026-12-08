```java
/**
 * Searches for the first occurrence of a target array within a specified range
 * of an array.
 *
 * @param array the array to search
 * @param target the sequence of elements to find
 * @param fromIndex the inclusive starting index of the search range
 * @param toIndex the exclusive ending index of the search range
 * @return the index of the first occurrence of the target sequence, or {@code -1}
 *         if the target is not found; returns {@code fromIndex} if the target is empty
 */
  public static int indexOf(int[] array, int[] target, int fromIndex, int toIndex) {
    checkNotNull(array, "array");
    checkNotNull(target, "target");
    checkPositionIndexes(fromIndex, toIndex, array.length);
    if (target.length == 0) {
      return fromIndex;
    }

    outer:
    for (int i = fromIndex; i < toIndex - target.length + 1; i++) {
      for (int j = 0; j < target.length; j++) {
        if (array[i + j] != target[j]) {
          continue outer;
        }
      }
      return i;
    }
    return -1;
  }
```
