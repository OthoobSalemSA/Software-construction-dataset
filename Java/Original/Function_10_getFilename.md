source : https://github.com/spring-projects/spring-framework/blob/main/spring-core/src/main/java/org/springframework/util/StringUtils.java

  /**
	 * Extract the filename from the given Java resource path.
	 *
	 * <p>Examples:
	 *
	 * <ul>
	 * <li>{@code "my/path/myfile.txt"} &rarr; {@code "myfile.txt"}
	 * <li>{@code "myfolder"} &rarr; {@code "myfolder"}
	 * <li>{@code "myfile.txt"} &rarr; {@code "myfile.txt"}
	 * <li>{@code ""} &rarr; {@code ""}
	 * <li>{@code null} &rarr; {@code null}
	 * </ul>
	 *
	 * @param path the file path (may be {@code null})
	 * @return the extracted filename, the original path if it does not contain a
	 * forward slash ({@code "/"}), or {@code null} if the supplied path is {@code null}
	 */
   
	@Contract("null -> null; !null -> !null")
	public static @Nullable String getFilename(@Nullable String path) {
		if (path == null) {
			return null;
		}
    
		int separatorIndex = path.lastIndexOf(FOLDER_SEPARATOR_CHAR);
		return (separatorIndex != -1 ? path.substring(separatorIndex + 1) : path);
	}
