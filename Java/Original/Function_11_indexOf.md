source : https://github.com/google/guava/blob/master/guava/src/com/google/common/primitives/Ints.java#L200-L231

```java
  /**
   * Returns the start position of the first occurrence of the specified {@code target} within
   * {@code array} between {@code fromIndex} inclusive and {@code toIndex} exclusive, or {@code -1}
   * if there is no such occurrence.
   *
   * <p>More formally, returns the lowest index {@code i} such that {@code i >= fromIndex}, {@code i
   * + target.length <= toIndex}, and {@code Arrays.copyOfRange(array, i, i + target.length)}
   * contains exactly the same elements as {@code target}.
   *
   * @throws IndexOutOfBoundsException if {@code fromIndex < 0}, {@code toIndex > array.length}, or
   *     {@code fromIndex > toIndex}
   * @since NEXT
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
