/**
 * Removes all whitespace characters from the given character sequence.
 *
 * @param str the character sequence to process
 * @return a new character sequence with all whitespace characters removed,
 *         or the original sequence if it is null or empty
 */

public static CharSequence trimAllWhitespace(CharSequence str) {
		if (!hasLength(str)) {
			return str;
		}

		int len = str.length();
		StringBuilder sb = new StringBuilder(str.length());
		for (int i = 0; i < len; i++) {
			char c = str.charAt(i);
			if (!Character.isWhitespace(c)) {
				sb.append(c);
			}
		}
		return sb;
	}
