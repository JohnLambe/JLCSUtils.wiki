The framework provides an interface, _IMessageDialogService_ , for displaying a message to the user, with text and one or more buttons.

These messages can have additional details, such as a type and category, which can affect the appearance of messages, and diagnostic or low-level details, which may be hidden from the user until they request them. The handling of these details depends on the user interface implementation. The current WinForms implementation ignores them.

The framework supports adding interceptors and loggers. Loggers are given details of all messages shown and the user's responses (so that they can log them), after the user responds to the dialog.
Interceptors are fired before showing the dialog, and can modify or suppress messages (based on an ID provided when showing them). This enables having a central configuration of which messages (confirmation messages and warnings, etc.) are shown and which are suppressed. This can simplify the code by removing the code to look up configuration settings and conditionally suppress dialogs.


    /// <summary>
    /// Interface to a system for showing message dialogs etc.
    /// </summary>
    public interface IMessageDialogService
    {
        /// <summary>
        /// Show a message (dialog etc.).
        /// </summary>
        /// <param name="parameters">Details of the message to be shown.</param>
        /// <returns>Indicates which option was chosen, when the message has multiple options (e.g. buttons).</returns>
        /// <typeparam name="TResult">The type of the result - depends on the message.</typeparam>
        TResult ShowMessage<TResult>(IMessageDialogModel<TResult> messageModel);
    }


    /// <summary>
    /// Model of a message dialog.
    /// </summary>
    /// <typeparam name="TResult">The type returned when an option is chosen in the dialog.</typeparam>
    public interface IMessageDialogModel
    {
        string InstanceId { get; }

        MessageDisplayType DisplayType { get; set; }

        string Title { get; set; }
        string Message { get; set; }

        [IconId]
        string Icon { get; set; }

        [IconId]
        string MessageImage { get; set; }

        MessageType MessageType { get; set; }
        string MessageTypeId { get; set; }

        Exception Exception { get; set; }

        string DiagnosticMessage { get; set; }

        IOptionCollection Options { get; set; }

        MessageDialogInterceptFlags InterceptFlags { get; }

        event MessageDialogRespondedDelegate Responded;

        void FireResponded(object messageDialogResult);
    }
