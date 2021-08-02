It extends the Equatable class to compare values, rather than their placement in memory.
# AuthState

# Constructors
* ```AuthUser user```
* ```AuthStatus status```

## enum AuthStatus
This is an enum that passed into the constructor and has 3 enums with Factory constructors for each one.
1. unknown
2. authenticated
3. unauthenticated

## Factory constructors
1. ```factory AuthState.unknown() => const AuthState();``` gives the initial value.
2. ```factory AuthState.authenticated({@required auth.User user}) => {AuthState(return user: user, status: AuthStatus.authenticated);}```
3. ```factory AuthState.unauthenticated() => const AuthState(status: AuthStatus.unauthenticated);```

# AuthEvent

# AuthBloc