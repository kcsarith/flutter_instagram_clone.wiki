Welcome to the flutter_instagram_clone wiki!

The main.dart file is where it all begins. There are about just as many Blocs and Cubits as there are screens.

# Repository
There is only one repository, and that is the ```AuthRepository``` which communicates with the Firebase servers. Repositories are usually attached to Blocs and Cubits in the constructor as well as in the ```RepositoryProvider``` for the main.dart file.
# Bloc
Usually have streams, yields data and is triggered by ```add(Event)```
* AuthBloc - listens if the user changes.
* CommentsBloc
* NotificationBloc
* ProfileBloc
* EditProfileBloc

# Cubit
Emits states with streams hidden.
* LoginCubit
* SignupCubit
* NavCubit
* SearchCubit
* CreatePostCubit

# Screens
* Splash
* Login
* Signup
* Nav - The screens nested in the Nav do not have their own Scaffold.
  * Comments
  * Search
  * CreatePost
  * Notification
  * Profile
    * EditProfile

# Enums
* BottomNavItem - Pretty clever with mapping them to icons in nav_screen.dart

# Models
* Failure
* User