/**
 * Returns a string consisting of the specified string repeated a given number of times.
 *
 * @param string the string to repeat
 * @param count the number of times to repeat the string
 * @return the repeated string, or an empty string if {@code count} is zero
 * @throws NullPointerException if {@code string} is null
 * @throws IllegalArgumentException if {@code count} is negative
 * @throws ArrayIndexOutOfBoundsException if the resulting string exceeds the maximum array size
 */
@InlineMe(replacement = "string.repeat(count)")
@InlineMeValidationDisabled("Java 11+ API only")
public static String repeat(String string, int count) {
  checkNotNull(string);

  if (count <= 1) {
    checkArgument(count >= 0, "invalid count: %s", count);
    return (count == 0) ? "" : string;
  }

  int len = string.length();
  long longSize = (long) len * (long) count;
  int size = (int) longSize;
  if (size != longSize) {
    throw new ArrayIndexOutOfBoundsException("Required array size too large: " + longSize);
  }

  char[] array = new char[size];
  string.getChars(0, len, array, 0);
  int n;
  for (n = len; n < size - n; n <<= 1) {
    arraycopy(array, 0, array, n, n);
  }
  arraycopy(array, 0, array, n, size - n);
  return new String(array);
}
