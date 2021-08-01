# Constructor
* ```final Map<BottomNavItem, IconData> items```
* ```final BottomNavItem selectedItem```
* ```final Function(int) onTap;```

# Widgets
## BottomNavigationBar
### Properties
* type: BottomNavigationBar.fixed, used to change the icon's spacing
* backgroundColor: takes in a Color.
* selectedItemColor: takes in a Color as well, but in this case, it used ```Theme.of(context).primaryColor```
* unselectedItemColor: takes in a Color.
* showSelectedLabels: false, which is used to make the nav items not move when selected for centering vertical purposes.
* showUnselectedLabels: false, which is used to make the nav items not move when unselected for centering vertical purposes.
* currentIndex: in this case, it uses the ```selectedItem``` parameter's index of the ```BottomNavItem``` like so
```dart
BottomNavItem.values.indexOf(selectedItem)
```
* onTap: will just take in the ```onTap``` parameter from the constructor.
* items: Takes in props of a ```final Map<BottomNavItem, IconData> items``` and maps the item, and icon to a ```MapEntry(item.toString(), BottomNavigationBarItem())``` with an empty label, and the icon like so.
```dart
@override
Widget build (BuildContext context){
  return BottomNavigationBar(
    items: items.map(item, icon)=> MapEntry(
      item.toString(),
      BottomNavigationBarItem(
        label: '',
        icon: Icon(icon, size: 30.0),
        ),
      ))
    .values.toList(),
  );
}
```
