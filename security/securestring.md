# Secure String

Secure string extensions.

In `Trivial.Security` namespace of `Trivial.dll` [library](./core).

## Secure string utility

Now you can convert or append a string to a secure string easily.

```csharp
var plain = "Hello";
var secureStr = plain.ToSecure();
secureStr.AppendString(" world!");
```

And if you use a `SecureString` to store the password, and you will get a helper to set new password with old checking now.

```csharp
var password = "123456".ToSecure();

// You need pass the arguments with the new password,
// optional old password and optional confirm new password.
password.Set("654321", "123456", "654321");

// Convert to plain string.
password.ToUnsecureString(); // --> 654321
```
