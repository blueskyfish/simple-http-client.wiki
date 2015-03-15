## Setup the logging on Android platform.

The simple http client use the java logging. Here is a short description in order to get the log messages on the Android platform.

[http://stackoverflow.com/questions/4561345/how-to-configure-java-util-logging-on-android](http://stackoverflow.com/questions/4561345/how-to-configure-java-util-logging-on-android)

My prefered method is the create new handler in the Android project:

First: Create a new handler class:
```java
public class MyAdroidHandler extends Handler implements DalvikLogHandler {
	/**
	 * Holds the formatter for all Android log handlers.
	 */
	private static final Formatter THE_FORMATTER = new Formatter() {
		@Override
		public String format(LogRecord r) {
			Throwable thrown = r.getThrown();
			if (thrown != null) {
				StringWriter sw = new StringWriter();
				PrintWriter pw = new FastPrintWriter(sw, false, 256);
				sw.write(r.getMessage());
				sw.write("\n");
				thrown.printStackTrace(pw);
				pw.flush();
				return sw.toString();
			} else {
				return r.getMessage();
			}
		}
	};
	/**
	 * Constructs a new instance of the Android log handler.
	 */
	public AndroidHandler() {
		setFormatter(THE_FORMATTER);
	}
	@Override
	public void close() {
		// No need to close, but must implement abstract method.
	}
	
	@Override
	public void flush() {
		// No need to flush, but must implement abstract method.
	}
	@Override
	public void publish(LogRecord record) {
		int level = getAndroidLevel(record.getLevel());
		String tag = DalvikLogging.loggerNameToTag(record.getLoggerName());
		// if (!Log.isLoggable(tag, level)) {
		//	return;
		//}
		try {
			String message = getFormatter().format(record);
			Log.println(level, tag, message);
		} catch (RuntimeException e) {
			Log.e("AndroidHandler", "Error logging message.", e);
		}
	}
	public void publish(Logger source, String tag, Level level, String message) {
		// TODO: avoid ducking into native 2x; we aren't saving any formatter calls
		int priority = getAndroidLevel(level);
		if (!Log.isLoggable(tag, priority)) {
			return;
		}
		try {
			Log.println(priority, tag, message);
		} catch (RuntimeException e) {
			Log.e("AndroidHandler", "Error logging message.", e);
		}
	}
	/**
	 * Converts a {@link java.util.logging.Logger} logging level into an Android one.
	 *
	 * @param level The {@link java.util.logging.Logger} logging level.
	 *
	 * @return The resulting Android logging level.
	 */
	static int getAndroidLevel(Level level) {
		int value = level.intValue();
		if (value >= 1000) { // SEVERE
			return Log.ERROR;
		} else if (value >= 900) { // WARNING
			return Log.WARN;
		} else if (value >= 800) { // INFO
			return Log.INFO;
		} else {
			return Log.DEBUG;
		}
	}
}
```

Second: Register the new handler in the Activity

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
	super.onCreate(savedInstanceState);
	setContentView(R.layout.activity_main);
	...
	LogManager.getLogManager().getLogger("").addHandler(new MyAndroidHandler());
	java.util.logging.Logger.getLogger("kirchnerei.httpclient").setLevel(Level.FINE);
}
```