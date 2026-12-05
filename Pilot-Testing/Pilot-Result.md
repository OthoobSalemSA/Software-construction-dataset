
Pilot Testing Results

3. Pilot Function 01 – Java
Function Name: countOccurrencesOf
Source: Spring Framework – GitHub (https://github.com/spring-projects/spring-framework/blob/main/spring-core/src/main/java/org/springframework/util/StringUtils.java#L2869-L2902)
Original Function Code
public static int countOccurrencesOf(String str, String sub) {
    if (!hasLength(str) || !hasLength(sub)) {
        return 0;
    }

    int count = 0;
    int pos = 0;
    int idx;

    while ((idx = str.indexOf(sub, pos)) != -1) {
        ++count;
        pos = idx + sub.length();
    }

    return count;
}
ChatGPT Generated Comment
/**
 * Counts the number of non-overlapping occurrences of a substring within a string.
 *
 * @param str the string to search in
 * @param sub the substring to count
 * @return the number of non-overlapping occurrences, or {@code 0} if either argument
 *         is null, empty, or contains no occurrences
 */
Evaluation
Format: Correct
Length: Appropriate
Invented Claims: None




4. Pilot Function 02 – Java
Function Name: commonPrefix
Source: Google Guava – GitHub (https://github.com/google/guava/blob/master/guava/src/com/google/common/base/Strings.java#L1123-L1159)
Original Function Code
public static String commonPrefix(CharSequence a, CharSequence b) {
    checkNotNull(a);
    checkNotNull(b);

    int maxPrefixLength = min(a.length(), b.length());
    int p = 0;

    while (p < maxPrefixLength && a.charAt(p) == b.charAt(p)) {
        p++;
    }

    if (validSurrogatePairAt(a, p - 1) || validSurrogatePairAt(b, p - 1)) {
        p--;
    }

    return a.subSequence(0, p).toString();
}
ChatGPT Generated Comment
/**
 * Returns the longest common prefix shared by two character sequences.
 * If the common prefix ends with an unmatched surrogate, it is excluded
 * to ensure the result does not contain a partial surrogate pair.
 *
 * @param a the first character sequence
 * @param b the second character sequence
 * @return the longest common prefix of {@code a} and {@code b}
 * @throws NullPointerException if either sequence is {@code null}
 */
Evaluation
Format: Correct
Length: Appropriate
Invented Claims: None




5. Pilot Function 03 – Python
Function Name: strip_outer_brackets
Source: Irodori-TTS – GitHub (https://github.com/Aratako/Irodori-TTS/blob/main/irodori_tts/text_normalization.py#L357-L400)
Original Function Code
def strip_outer_brackets(text: str) -> str:
    pairs = {"「": "」", "『": "』", "（": "）", "〖": "〗", "(": ")"}

    while True:
        if len(text) < 2:
            break

        start_char = text[0]
        end_char = text[-1]

        if start_char in pairs and pairs[start_char] == end_char:
            depth = 0
            is_enclosing_all = True

            for i, char in enumerate(text):
                if char == start_char:
                    depth += 1
                elif char == end_char:
                    depth -= 1

                if depth == 0 and i < len(text) - 1:
                    is_enclosing_all = False
                    break

            if is_enclosing_all and depth == 0:
                text = text[1:-1]
                continue

        break

    return text
ChatGPT Generated Comment
"""
Remove matching outer brackets from the text while they enclose the entire
string, repeating until no more enclosing pairs can be removed.

Args:
    text: The string to process.

Returns:
    The string with all removable outer bracket pairs stripped.
"""
Evaluation
Format: Correct
Length: Appropriate
Invented Claims: None
