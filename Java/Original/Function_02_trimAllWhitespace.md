source: https://github.com/spring-projects/spring-framework/blob/main/spring-core/src/main/java/org/springframework/util/StringUtils.java?utm_source=chatgpt.com#L229-L251

/**
	 * Trim <em>all</em> whitespace from the given {@code CharSequence}:
	 * leading, trailing, and in between characters.
	 * @param str the {@code CharSequence} to check
	 * @return the trimmed {@code CharSequence}
	 * @since 5.3.22
	 * @see #trimAllWhitespace(String)
	 * @see java.lang.Character#isWhitespace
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
