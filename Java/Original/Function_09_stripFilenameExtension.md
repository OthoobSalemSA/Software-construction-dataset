source: https://github.com/spring-projects/spring-framework/blob/main/spring-core/src/main/java/org/springframework/util/StringUtils.java

/**
 * Strip the filename extension from the given Java resource path,
 * for example, "mypath/myfile.txt" &rarr; "mypath/myfile".
 * @param path the file path
 * @return the path with stripped filename extension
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
