### Registration:
* We developed a React registration page where unregistered users can input their information, including their name, email address, password, role.
* Client-side validation ensures that fields are correctly filled, email addresses are in the correct format, and passwords meet security standards.
* When the user submits the registration form, a POST request is sent to the backend to create a new user.
* Backend responses, including error handling, such as if the email address is already in use, are managed.

### Login
* We created a React login page where registered users can log in by providing their email address and password.
* A POST request is sent to the backend for user authentication.
* Backend responses, including receiving the JWT token upon successful authentication, are managed.
* The JWT token is stored in cookies or browser local storage for future use.

### Password Reset

* Users have the option to reset their password in case of forgetfulness or loss.
* A React password reset page or form allows users to input their email address.
* A request is sent to the backend to generate a password reset link via email.
* Users can click on this link to reset their password.

### Logout
* Users can log out by clicking a logout button in the user interface.
* Upon logout, the JWT token stored in cookies or browser local storage is cleared.
