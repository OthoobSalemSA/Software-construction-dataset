/**
 * Formats a template string by replacing each {@code %s} placeholder with the
 * corresponding argument. If there are more arguments than placeholders, the
 * remaining arguments are appended in square brackets. Null values are handled
 * gracefully.
 *
 * @param template the format string, which may be null
 * @param args the arguments to substitute into the template, which may be null
 * @return the formatted string with placeholders replaced and excess arguments appended
 */
public static String lenientFormat(
    @Nullable String template, @Nullable Object @Nullable ... args) {
  template = String.valueOf(template);

  if (args == null) {
    args = new Object[] {"(Object[])null"};
  }

  StringBuilder builder = new StringBuilder(template.length() + 16 * args.length);
  int templateStart = 0;
  int i = 0;
  while (i < args.length) {
    int placeholderStart = template.indexOf("%s", templateStart);
    if (placeholderStart == -1) {
      break;
    }
    builder.append(template, templateStart, placeholderStart);
    builder.append(lenientToString(args[i++]));
    templateStart = placeholderStart + 2;
  }
  builder.append(template, templateStart, template.length());

  if (i < args.length) {
    String prefix = " [";
    for (; i < args.length; i++) {
      builder.append(prefix);
      builder.append(lenientToString(args[i]));
      prefix = ", ";
    }
    builder.append(']');
  }

  return builder.toString();
}
