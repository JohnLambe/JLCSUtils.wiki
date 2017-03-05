The WinForms implementation of the menu is not written yet. It currently just builds the model.


The menu system provides the ability to define a menu structure and register items into it, using attributes.
Invoking a menu item in the user interface invokes a handler on an attributed class (or instantiated a presenter).

The core framework builds a tree structure to represent the menu. This structure can be consumed by a menu user interface.
Items in this model have delegates for invoking the menu items.


### Creating a menu structure

A menu is created using the attribute _MenuAttribute_ .

e.g.

    [assembly: Menu(null, "#MainMenu", "Main Menu")]

creates a main menu.
   * The first parameter is the ID of the menu that this one is being added to - _null_ for no parent.
   * The second parameter is the ID of the new menu. In this case, '#MainMenu' is the whole menu structure. This item does not appear in the menu itself. It immediate children are the top-level menus. The ID of this is given to the menu builder to populate a menu user interface with this menu structure.
   * The third parameter is the name of the menu.
See the documentation comments for the full set of properties.

This attribute can be placed on a class or an assembly. If placed on a class, it doesn't actually use the it for anything, but it can be placed on a class related to the menu, e.g. the main menu might be placed on the form that contains the menu.

### Creating menus

    [assembly: Menu("#MainMenu", "#Menu1", "Menu 1", Order = 1000)]

Creates a menu within the '#MainMenu' menu structure created above. This is a top level menu called "Menu 1".

The optional _Order_ property determines the sorting order of items within this menu (they are sorted in ascending order of this value). It is recommended to use numbers with large gaps between them, so that items can be inserted in between existing ones.


    [assembly: Menu("#Menu1", "#SubMenu", "Sub Menu")]

Creates a sub-menu within this '#Menu1'.

### Adding items to menus

This is simple handler for a menu item in the sub-menu created above:

    [MenuItem("#SubMenu", "Non-Presenter Menu Item", Order = 2000)]
    public class NonPresenterMenuItem
    {
        public static bool MenuExecute()
        {
            Console.Out.WriteLine("PresenterInMenu invoked");
            return true;
        }
    }

The first parameter is the menu that this item is added to.
The second parameter is the displayed name. The ID of a menu item is optional (not supplied here).

See the documentation comment in _MenuItemAttribute_ for all the properties.

Invoking the menu item gets an instance of this class from the dependency injection container and invokes the _MenuExecute_ method.


A presenter can also be registered.
e.g.

    [MenuItem("#SubMenu", "Presenter Menu Item", Order = 1500)]
    public class PresenterInMenu : IPresenter
    {
        public object Show()
        {
            Console.Out.WriteLine("PresenterInMenu invoked");
            return "PresenterInMenu";
        }
    }

This will appear before the first item (because its _Order_ value is lower).
Invoking the menu item will cause the presenter to be created by the MVP framework in the usual way, and shown non-modally.

<!--
    [AttributeUsage(AttributeTargets.Class, AllowMultiple=true, Inherited=false)]
    public abstract class MenuAttributeBase : Attribute
    {
        public const string DefaultMenuSetId = "";

        /// <summary>
        /// Identifies the menu item (may be a menu or sub-menu).
        /// Must be unique among all items in an application (even if different assemblies) with the same effective MenuSetId.
        /// <para>Can be injected on invoking, so that the handler can tell where it was invoked from (if it appears in multiple menus).</para>
        /// </summary>
        public virtual string Id { get; set; }

        /// <summary>
        /// Id of the parent menu.
        /// null for top level items.
        /// </summary>
        public virtual string ParentId { get; set; }

        /// <summary>
        /// Identifies the menu (whole menu structure) that the item is in.
        /// If null, and the assembly has a <see cref="DefaultMenuSetId"/> attribute,
        /// its value is used.
        /// </summary>
        public virtual string MenuSetId { get; set; }

        /// <summary>
        /// Name as displayed in the menu.
        /// null for default (based on the class name).
        /// </summary>
        public virtual string DisplayName { get; set; }

        /// <summary>
        /// Character that can be typed to choose this item, while in the parent menu.
        /// </summary>
        public virtual char AcceleratorChar { get; set; }

        /// <summary>
        /// Items are sorted, within their parent, in ascending order of this value.
        /// </summary>
        public virtual int Order { get; set; }

        /// <summary>
        /// A key that can be pressed to invoke this item even when the menu is not open.
        /// </summary>
        public virtual KeyboardKey HotKey { get; set; }

        /// <summary>
        /// True iff this is a (sub)menu.
        /// </summary>
        public virtual bool IsMenu { get; }

        /// <summary>
        /// Parameters to be passed to the handler.
        /// </summary>
        public virtual object[] Params { get; set; }

        /// <summary>
        /// Rights or roles required to access this item.
        /// The user must have one of the rights specified by an element of the array.
        /// The format of the string depends on the consming system. It may specify a combination of rights/roles.
        /// (So elements of the array are ORed, but rights may be ANDed within each element.)
        /// </summary>
        public virtual string[] Rights { get; set; }

        /// <summary>
        /// Expression or value to filter on.
        /// </summary>
        public virtual string Filter { get; set; }
    }
-->