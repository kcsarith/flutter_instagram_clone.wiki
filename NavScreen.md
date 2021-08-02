The pages are rendered in a ```Stack()``` widget to keep the BottomNavBar persistent.

# Variables
* ```const Map<BottomNavItem, IconData> items``` which is an object of each bottom nav enum and icon data.
  * This will be passed down as a prop to the BottomNavBar

# Widgets
* ```WillPopScope()``` which returns false to not go back to LoginScreen.
* ```Scaffold()``` since this is going to be the laid out to all the screens.
  * ```BottomNavBar(items, selectedItem, onTap)``` which is a custom widget.
* ```TabNavigator``` is a custom widget.