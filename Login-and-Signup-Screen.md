The ```Static Route route``` returns a ```PageRouteBuilder()``` with a ```BlocProvider<Cubit>()``` that creates the ```Cubit()``` with an authRepository argument  ```context.read<AuthRepository>()``` and has the ```Screen()``` itself as the child.

# Screen Widget tree
* WillPopScope with an onWillPop returning false.
* ```GestureDetector``` that sets the ```FocusScope.of(context).onFocus()``` so we can close the onscreen keyboard when tapping outside.
  * ```BlockConsumer<Cubit, State>()``` that listens for errors and display a dialog
     * ```Scaffold``` builds the ```Scaffold``` with Form widgets.

# Providers

# Consumers

# Cubit interaction
Instead of using a TextController to control the ```TextFormField()```, it uses the ```onChanged: (value) {}``` property and just return the emailedChange(value) of the context's Cubit. ```return context.read<LoginCubit>().emailChanged(value)```