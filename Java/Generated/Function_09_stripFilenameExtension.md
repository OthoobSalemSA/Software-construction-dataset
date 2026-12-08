source: https://github.com/spring-projects/spring-framework/blob/main/spring-core/src/main/java/org/springframework/util/StringUtils.java

/**
 * Removes the file extension from a resource path when the last dot appears after the final folder separator.
 *
 * @param path the file path
 * @return the path without its filename extension, or the original path if no valid extension is found
 */
public static String stripFilenameExtension(String path) {
		int extIndex = path.lastIndexOf(DOT_CHAR);
		if (extIndex == -1) {
			return path;
		}

		int folderIndex = path.lastIndexOf(FOLDER_SEPARATOR_CHAR);
		if (folderIndex > extIndex) {
			return path;
		}

		return path.substring(0, extIndex);
	}
