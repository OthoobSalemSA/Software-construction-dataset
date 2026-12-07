/**
 * Determines whether the given character sequence contains at least one
 * non-whitespace character.
 *
 * @param str the character sequence to check, or {@code null}
 * @return {@code true} if the sequence is non-null and contains at least
 *         one non-whitespace character; {@code false} otherwise
 */


@Contract("null -> false")
	public static boolean hasText(@Nullable CharSequence str) {
		if (str == null) {
			return false;
		}

		int strLen = str.length();
		if (strLen == 0) {
			return false;
		}

		for (int i = 0; i < strLen; i++) {
			if (!Character.isWhitespace(str.charAt(i))) {
				return true;
			}
		}
		return false;
	}
