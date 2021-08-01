The State and the Cubit both have a ```copyWith``` variable allows modifying the State while maintaining the parts that were not modified. Calling copwyWith only changing the email for example will only modify email and sets null values (username, password) to the existing value.

# State
Has an enum placed on the global scope called ```Status```, which is used as a constructor for the State.
1. initial
2. submitting
3. success
4. error

## State Constructor
* ```String username```
* ```String email```
* ```String password```
* ```SignupStatus status```
* ```Failure failure```

## State Variables
* ```bool get isValid``` returns true or false based on ```(username.isNotEmpty && email.isNotEmpty && password.isNotEmpty ||
          status == Status.submitting)```

# Cubit
Has various ```stateChanged``` methods that emit the value passed in to change the state and also the status to ```State.initial()```.

The Cubit takes in an AuthRepository so if we want to use it in context of our Cubit, it needs to be typed to the type ```Cubit<AuthRepository>```.

## Cubit Constructor
* AuthRepository

## Cubit Methods
Since these Cubits extend State, they can use the ```state.copyWith``` despite only having the AuthRepository as the constructor and no state.

For login/signup, they will use the ```_authRepository.login/signup``` methods and emit success or failure state.
* usernameChanged(String value){emit(state.copyWith(username: value, status: Status.initial))}
* emailChanged(String value){emit(state.copyWith(email: value, status: Status.initial))}
* passwordChanged(String value){emit(state.copyWith(password: value, status: Status.initial))}
```
authEvent()
    if (!state.isFormValid || state.status == Status.submitting) {
      return;
    }
    emit(state.copyWith(status: Status.submitting));
```
No arguments need to be passed for the same reasons above, Cubit extends State it can be accessed by ```state``` dot something. That way it prevents spamming the submit button.
