source: https://github.com/spring-projects/spring-framework/blob/main/spring-core/src/main/java/org/springframework/util/StringUtils.java?utm_source=chatgpt.com#L229-L251

/**
	 * Trim leading and trailing whitespace from the given {@code String}.
	 * @param str the {@code String} to check
	 * @return the trimmed {@code String}
	 * @see java.lang.Character#isWhitespace
	 * @deprecated since 6.0, in favor of {@link String#strip()}
	 */
	@Deprecated(since = "6.0")
	public static String trimWhitespace(String str) {
		if (!hasLength(str)) {
			return str;
		}

		return str.strip();
	}
