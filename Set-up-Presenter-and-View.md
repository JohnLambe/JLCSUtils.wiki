### Create the classes and interfaces

#### Model
Choose or create a class for the model.
The model is accessible by both the Presenter and View.

For this example, we'll use this class as the model:

    public class Contact  // could also be called ContactModel
    {
        public int Id { get; set; }

        [MaxLength(20)]   // sets maximum length of edit box control
        [Required]        // Not handled yet
        public string Name { get; set; }

        public string Address { get; set; }
    }


#### Presenter
Create an interface for the new Presenter, which inherits the _IPresenter_ or a an interface derived from it. Use _IWindowPresenter_ if the Presenter can be shown like a window.

For this example, we use the following:

    public interface IEditContactPresenter : IPresenter
    {
    }

It doesn't add any custom members to the base interface.


Create a Presenter class.
The simplest way to do so is to subclass one of the provided base classes. Use PresenterWindow if the 

The Presenter class, should have the attribute _PresenterAttribute_ .

    [Presenter]
    public class EditContactPresenter : PresenterBase<IEditContactView, Contact>, IEditContactPresenter
    {
        public EditContactPresenter(IEditContactView view, 
            [MvpParam] Contact model,
            IControlBinderFactory binderFactory,
            IUiController uiController) : base(view, model, binderFactory)
        {
            this.UiController = uiController;
        }
    }

The _PresenterAttribute_ causes this Presenter to be registered in the DI container for the interface _IEditContactPresenter_ . This is formed by prepending "I" to the class name. If the interface had a different name, it would have to be specified in the _Interface_ property of _PresenterAttribute_ .

The first parameter is the view. Here it is passed to the base class constructor, which handles binding.

The second parameter is the model. The _MvpParamAttribute_ flags this to be provided as a parameter to presenter factory's _Create_ method.

The remaining parameters are injected from the DI container (because the don't have _MvpParamAttribute_ ). The next parameter, _binderFactory_, is passed to the base class constructor (where it is used to bind the controls).

The last parameter is a service used by this class (not needed by the base class), and is stored in a property of this class (this is typically a private/protected property or readonly field).


#### View
By default, the Presenter is mapped to the View by changing "Presenter" at the end of the Presenter's interface to "View", and getting the class registered for that interface from the DI container.

Create an interface for the new View, which inherits the _IView_ or a an interface derived from it. Use _IWindowView_ if the View is a window (rather than a panel, for example).

    public interface IEditContactView : IWindowView
    {
    }

This one doesn't add any members to the base interface.
This is the interface used by the Presenter to access the View, so some Views would have methods for actions not handled automatically by binding.

Create a View class.
The simplest way to do so is to subclass one of the provided base classes. Use WindowViewBase if the View is a window.

Create a UserControl in the Form Designer, add _ViewAttribute_ , change the base class, and declare it to implement the interface (which is implemented by the base class).

    [View]
    public partial class EditContactView : WindowViewBase, IEditContactView
    {
        public EditContactView()
        {
            InitializeComponent();
        }
    }

_ViewAttribute_ causes the View to be registered with the DI container, similarly to _PresenterAttribute_ .

### Binding controls

Each control in the View can specify the name of a property in the model that is bound to that control.
With the _GeneralControlBinder_ (default), the property name is specified in the _Tag_ property of the control. The _Tag_ value is a string containing the property name in square brackets.

### Forcing refresh
Changes made to Model properties by bound controls in the View automatically update the model, but changes made by the presenter do NOT cause the View to be updated automatically.

A presenter can call

    View.RefreshView();
to refresh the whole view from the model. (_View_ is the Presenter's reference to the view in its base class). This would be called after the presenter modifies the model.

Views can also call this method, and call also call an overload of it that takes a control, to refresh the control and all children (including indirect children).


### Binding handlers to buttons

Methods on the presenter are bound UI elements that invoke them using _MvpHandlerAttribute_ .
e.g.

        [MvpHandler(Name = "Ok")]
        public void HandleOkClick()
        {
            UiController.ShowMessage("Ok\nName: " + Model.Name);
            // Equivalent to: System.Windows.Forms.MessageBox.Show("Ok\nName: " + Model.Name);
        }

This gives the handler, the ID "Ok".
This ID can be specified on a button to make it invoke this method.
With unmodified WinForms controls in the default configuration, this is done by setting a Button control's _Tag_ property to "[Ok]".


### Button Container control
This is a control that contains a collection of buttons, that are automatically populated from the presenter - a panel with a horizontal strip or a vertical stack of buttons.

Note: The _ButtonsLayout_ property doesn't work yet.

e.g. This following creates two buttons in a ButtonContainer control whose _Filter_ property is "RightPanel":

        [MvpHandler(Filter = new string[] { "RightPanel" })]
        public void Command1()
        {
            UiController.ShowMessage("Command1");
        }

        [MvpHandler(DisplayName = "The 2nd command", Filter = new string[] { "RightPanel" })]
        public void Command2()
        {
        }

The captions of the buttons will be "Command 1" (derived from the name of the method, because there is no display name in the attribute) and "The 2nd command" (from the _DisplayName_ property of the attribute).

See the documentation comments on _MvpHandlerAttribute_ for all the properties.

