This is the default route of the application in the main.dart file.

It is just a ```CircularProgressIndicator()``` with a ```BlocListener``` that listens to the ```AuthBloc``` to check if they were logged in and pushes to the ```NavScreen``` if user is authenticated or to the ```LoginScreen``` if they are not.