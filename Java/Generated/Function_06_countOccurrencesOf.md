source: https://github.com/spring-projects/spring-framework/blob/main/spring-core/src/main/java/org/springframework/util/StringUtils.java

/**
 * Counts the number of non-overlapping occurrences of a substring in a given string.
 *
 * @param str the string to search in
 * @param sub the substring to search for
 * @return the number of occurrences, or 0 if either string is null or empty
 */
public static int countOccurrencesOf(String str, String sub) {
		if (!hasLength(str) || !hasLength(sub)) {
			return 0;
		}

		int count = 0;
		int pos = 0;
		int idx;

		while ((idx = str.indexOf(sub, pos)) != -1) {
			++count;
			pos = idx + sub.length();
		}

		return count;
	}
