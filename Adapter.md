# Adapter
Adapts one interface/class to another interface

Real world example from common logging

```C#
    public class CommonLogging.Log4NetLogger : CommonLogging.AbstractLogger
    {
        private readonly Log4net.ILogger _logger = null;
        private static Type callerStackBoundaryType;

        internal protected Log4NetLogger(Log4net.ILoggerWrapper log)
        {
            _logger = log.Logger;
        }

        public override bool IsTraceEnabled
        {
            get { return _logger.IsEnabledFor(Level.Trace); }
        }

        public override bool IsDebugEnabled
        {
            get { return _logger.IsEnabledFor(Level.Debug); }
        }

        public override bool IsInfoEnabled
        {
            get { return _logger.IsEnabledFor(Level.Info); }
        }

        public override bool IsWarnEnabled
        {
            get { return _logger.IsEnabledFor(Level.Warn); }
        }

        public override bool IsErrorEnabled
        {
            get { return _logger.IsEnabledFor(Level.Error); }
        }

        public override bool IsFatalEnabled
        {
            get { return _logger.IsEnabledFor(Level.Fatal); }
        }

        /// <summary>
        /// Sends the message to the underlying log4net system.
        /// </summary>
        /// <param name="logLevel">the level of this log event.</param>
        /// <param name="message">the message to log</param>
        /// <param name="exception">the exception to log (may be null)</param>
        protected override void WriteInternal(LogLevel logLevel, object message, Exception exception)
        {
            // determine correct caller - this might change due to jit optimizations with method inlining
            if (callerStackBoundaryType == null)
            {
                lock (this.GetType())
                {
                    StackTrace stack = new StackTrace();
                    Type thisType = this.GetType();
                    callerStackBoundaryType = typeof(AbstractLogger);
                    for (int i = 1; i < stack.FrameCount; i++)
                    {
                        if (!IsInTypeHierarchy(thisType, stack.GetFrame(i).GetMethod().DeclaringType))
                        {
                            callerStackBoundaryType = stack.GetFrame(i-1).GetMethod().DeclaringType;
                            break;
                        }
                    }
                }
            }

            Level level = GetLevel(logLevel);
            _logger.Log(callerStackBoundaryType, level, message, exception);
        }

    ...
```