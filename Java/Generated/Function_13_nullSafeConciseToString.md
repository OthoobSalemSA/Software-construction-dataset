```java
/**
 * Returns a concise, null-safe string representation of the given object,
 * handling common types such as optionals, arrays, collections, maps, and
 * simple value types specially. Complex objects are represented by their
 * type name and identity hash code.
 *
 * @param obj the object to represent, or {@code null}
 * @return a concise string representation of the object, or the null
 *         representation if the object is {@code null}
 */
	public static String nullSafeConciseToString(@Nullable Object obj) {
		if (obj == null) {
			return NULL_STRING;
		}
		if (obj instanceof Optional<?> optional) {
			return (optional.isEmpty() ? "Optional.empty" :
				"Optional[%s]".formatted(nullSafeConciseToString(optional.get())));
		}
		if (obj.getClass().isArray()) {
			return (Array.getLength(obj) == 0 ? EMPTY_ARRAY : NON_EMPTY_ARRAY);
		}
		if (obj instanceof Collection) {
			return COLLECTION;
		}
		if (obj instanceof Map) {
			return MAP;
		}
		if (obj instanceof Class<?> clazz) {
			return clazz.getName();
		}
		if (obj instanceof Charset charset) {
			return charset.name();
		}
		if (obj instanceof TimeZone timeZone) {
			return timeZone.getID();
		}
		if (obj instanceof ZoneId zoneId) {
			return zoneId.getId();
		}
		if (obj instanceof CharSequence charSequence) {
			return StringUtils.truncate(charSequence);
		}
		Class<?> type = obj.getClass();
		if (ClassUtils.isSimpleValueType(type)) {
			String str = obj.toString();
			if (str != null) {
				return StringUtils.truncate(str);
			}
		}
		return type.getTypeName() + "@" + getIdentityHexString(obj);
	}
```
