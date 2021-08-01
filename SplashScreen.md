This is the default route of the application in the main.dart file.

It is just a ```Scaffold()``` widget with a ```CircularProgressIndicator()``` and a ```BlocListener``` that listens to the ```AuthBloc``` to check if they were logged in where it pushes to the ```NavScreen.routeName``` if user is authenticated or to the ```LoginScreen.routeName``` if they are not.