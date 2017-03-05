### Create the classes and interfaces

#### Model

#### Presenter
Create an interface for the new Presenter, which inherits the _IPresenter_ or a an interface derived from it. Use _IWindowPresenter_ if the Presenter can be shown like a window.


Create a Presenter class.
The simplest way to do so is to subclass one of the provided base classes. Use PresenterWindow if the 

The Presenter class, should have the attribute _PresenterAttribute_ .

#### View
Create an interface for the new View, which inherits the _IView_ or a an interface derived from it. Use _IWindowView_ if the View is a window (rather than a panel, for example).


Create a View class.
The simplest way to do so is to subclass one of the provided base classes. Use WindowViewBase if the View is a window.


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

