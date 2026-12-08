source: https://github.com/spring-projects/spring-framework/blob/main/spring-core/src/main/java/org/springframework/util/StringUtils.java

/**
 * Extracts the file extension from a given resource path.
 *
 * @param path the file path, which may be null
 * @return the file extension, an empty string if the path ends with a dot,
 *         or null if the path is null or has no valid extension
 */
@Contract("null -> null")
public static @Nullable String getFilenameExtension(@Nullable String path) {
		if (path == null) {
			return null;
		}

		int extIndex = path.lastIndexOf(DOT_CHAR);
		if (extIndex == -1) {
			return null;
		}

		int folderIndex = path.lastIndexOf(FOLDER_SEPARATOR_CHAR);
		if (folderIndex > extIndex) {
			return null;
		}

		return path.substring(extIndex + 1);
	}
