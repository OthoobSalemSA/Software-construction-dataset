source: https://github.com/spring-projects/spring-framework/blob/main/spring-core/src/main/java/org/springframework/util/StringUtils.java

/**
 * Removes all characters from the input string that are present in the specified set of characters.
 *
 * @param inString the original string
 * @param charsToDelete the characters to remove
 * @return the resulting string, or the original string if either input is null or empty
 */
public static String deleteAny(String inString, @Nullable String charsToDelete) {
		if (!hasLength(inString) || !hasLength(charsToDelete)) {
			return inString;
		}

		int lastCharIndex = 0;
		char[] result = new char[inString.length()];
		for (int i = 0; i < inString.length(); i++) {
			char c = inString.charAt(i);
			if (charsToDelete.indexOf(c) == -1) {
				result[lastCharIndex++] = c;
			}
		}

		if (lastCharIndex == inString.length()) {
			return inString;
		}

		return new String(result, 0, lastCharIndex);
	}
