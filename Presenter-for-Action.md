
e.g.

    [PresenterForAction(typeof(Contact), typeof(IEditPresenter))]
    public class EditContactPresenter : PresenterBase<IEditContactView, Contact>, IEditContactPresenter
    {
        ....

<!--
    public interface IEditContactPresenter : IPresenter
    {
    }
-->

This attribute specifies that the presenter can do the action represented by _IEditPresenter_ (i.e. to Edit something) on the model _Contact_ - it is the presenter for Editing a Contact.

This enables generic classes to locate a presenter to do an action on a class that could be a specified by a generic type parameter (e.g. for a generic Edit presenter).
