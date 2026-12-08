source: https://github.com/spring-projects/spring-framework/blob/main/spring-core/src/main/java/org/springframework/util/StringUtils.java

/**
 * Extracts the filename from a resource path using the last forward slash as the separator.
 *
 * @param path the file path, which may be null
 * @return the filename after the last forward slash, the original path if no slash exists, or null if the path is null
 */
@Contract("null -> null; !null -> !null")
public static @Nullable String getFilename(@Nullable String path) {
		if (path == null) {
			return null;
		}

		int separatorIndex = path.lastIndexOf(FOLDER_SEPARATOR_CHAR);
		return (separatorIndex != -1 ? path.substring(separatorIndex + 1) : path);
	}
