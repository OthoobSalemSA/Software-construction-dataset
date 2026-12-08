source : https://github.com/spring-projects/spring-framework/blob/main/spring-core/src/main/java/org/springframework/util/StringUtils.java#L838-L897

```java
	/**
	 * Decode the given encoded URI component value by replacing each
	 * "<i>{@code %xy}</i>" sequence with a hexadecimal representation of the
	 * character in the specified character encoding, leaving other characters
	 * unmodified.
	 * @param source the encoded URI component value
	 * @param charset the character encoding to use to decode the "<i>{@code %xy}</i>"
	 * sequences
	 * @return the decoded value
	 * @throws IllegalArgumentException if the given source contains invalid encoded
	 * sequences
	 * @since 5.0
	 * @see java.net.URLDecoder#decode(String, String) java.net.URLDecoder#decode
	 * for HTML form decoding
	 */
	public static String uriDecode(String source, Charset charset) {
		int length = source.length();
		int firstPercentIndex = source.indexOf('%');
		if (length == 0 || firstPercentIndex < 0) {
			return source;
		}

		StringBuilder output = new StringBuilder(length);
		output.append(source, 0, firstPercentIndex);
		byte[] bytes = null;
		int i = firstPercentIndex;
		while (i < length) {
			char ch = source.charAt(i);
			if (ch == '%') {
				try {
					if (bytes == null) {
						bytes = new byte[(length - i) / 3];
					}

					int pos = 0;
					while (i + 2 < length && ch == '%') {
						bytes[pos++] = (byte) HexFormat.fromHexDigits(source, i + 1, i + 3);
						i += 3;
						if (i < length) {
							ch = source.charAt(i);
						}
					}

					if (i < length && ch == '%') {
						throw new IllegalArgumentException("Incomplete trailing escape (%) pattern");
					}

					output.append(new String(bytes, 0, pos, charset));
				}
				catch (NumberFormatException ex) {
					throw new IllegalArgumentException("Invalid encoded sequence \"" + source.substring(i) + "\"");
				}
			}
			else {
				output.append(ch);
				i++;
			}
		}
		return output.toString();
	}
```
