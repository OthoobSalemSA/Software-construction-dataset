source: https://github.com/spring-projects/spring-framework/blob/main/spring-core/src/main/java/org/springframework/util/StringUtils.java

/**
 * Extract the filename extension from the given Java resource path.
 *
 * <p>Examples:
 *
 * <ul>
 * <li>{@code "my/path/myfile.txt"} &rarr; {@code "txt"}
 * <li>{@code "myfile.txt"} &rarr; {@code "txt"}
 * <li>{@code "my/path/myfile."} &rarr; {@code ""}
 * <li>{@code "myfile"} &rarr; {@code null}
 * <li>{@code ""} &rarr; {@code null}
 * <li>{@code null} &rarr; {@code null}
 * </ul>
 * @param path the file path (may be {@code null})
 * @return the extracted filename extension (potentially an empty string), or
 * {@code null} if the provided path is {@code null} or does not contain a dot
 * ({@code "."})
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
