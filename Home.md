Welcome to the flutter_instagram_clone wiki!
There are about just as many Blocs and Cubits as there are screens.

# Repository
There is only one repository, and that is the ```AuthRepository``` which communicates with the Firebase servers. Repositories are usually attached to Blocs and Cubits in the constructor as well as in the ```RepositoryProvider``` for the main.dart file.
# Bloc
* AuthBloc
* CommentsBloc
* NotificationBloc
* ProfileBloc
* EditProfileBloc

# Cubit
* LoginCubit
* SignupCubit
* NavCubit
* SearchCubit
* CreatePostCubit

# Screens
* Splash
* Login
* Signup
* Nav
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