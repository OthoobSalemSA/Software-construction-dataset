```java
/**
 * Returns the specified string padded at the beginning with the given character
 * until it reaches the minimum length. If the string is already long enough,
 * it is returned unchanged.
 *
 * @param string the string to pad; must not be null
 * @param minLength the minimum desired length of the resulting string
 * @param padChar the character used for padding
 * @return the padded string, or the original string if its length is already
 *         greater than or equal to {@code minLength}
 */
  public static String padStart(String string, int minLength, char padChar) {
    checkNotNull(string);
    if (string.length() >= minLength) {
      return string;
    }
    StringBuilder sb = new StringBuilder(minLength);
    for (int i = string.length(); i < minLength; i++) {
      sb.append(padChar);
    }
    sb.append(string);
    return sb.toString();
  }
```
