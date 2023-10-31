<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ASP.NET Custom Identity Starter Documentation</title>
    <link rel="stylesheet" href="styles.css"> <!-- Link to your CSS for styling -->
</head>
<body>
    <header>
        <h1>ASP.NET Custom Identity Starter Documentation</h1>
    </header>
    <nav>
        <ul>
            <li><a href="#ApplicationUser">ApplicationUser Class</a></li>
            <!-- Add other classes or sections as links here -->
        </ul>
    </nav>
    <main>
        <section id="ApplicationUser">
            <h2>🧩 ApplicationUser Class</h2>
            <p>The <code>ApplicationUser</code> class extends the base <code>IdentityUser</code> class and introduces enhanced user profile features, contact details, preferences, and account-related attributes.</p>

            <h3>Profile Information</h3>
            <p>This section provides basic personal details of a user.</p>
            <ul>
                <li><strong>FirstName:</strong> Represents the user's first name.</li>
                <li><strong>LastName:</strong> Represents the user's last name.</li>
                <li><strong>DateOfBirth:</strong> Represents the user's date of birth.</li>
                <li><strong>ProfilePictureUrl:</strong> URL pointing to the user's profile picture.</li>
                <li><strong>Gender:</strong> Represents the user's gender. Can be null. Consider using an Enum for a predefined set of genders.</li>
            </ul>

            <h3>Contact Information</h3>
            <p>Details pertaining to the user's contact data.</p>
            <ul>
                <li><strong>Address:</strong> Represents the user's address.</li>
                <li><strong>City:</strong> Represents the city of the user.</li>
                <li><strong>State:</strong> Represents the state of the user.</li>
                <li><strong>Country:</strong> Represents the country of the user.</li>
                <li><strong>PostalCode:</strong> Represents the postal code of the user.</li>
            </ul>

            <h3>Account Metadata</h3>
            <p>Metadata related to the user's account and its state.</p>
            <ul>
                <li><strong>RegistrationDate:</strong> Timestamp when the user registered. Defaults to the current date and time.</li>
                <li><strong>LastLoginDate:</strong> The last date and time the user logged in.</li>
                <li><strong>IsProfileComplete:</strong> Flag indicating if the user's profile is complete.</li>
            </ul>

            <h3>Preferences</h3>
            <p>User-defined preferences related to system interaction.</p>
            <ul>
                <li><strong>PreferredLanguage:</strong> User's chosen language for the platform.</li>
                <li><strong>TimeZone:</strong> User's preferred time zone setting.</li>
                <li><strong>Theme:</strong> Chosen UI theme by the user (e.g., light, dark).</li>
            </ul>

            <h3>Custom Flags or Toggles</h3>
            <ul>
                <li><strong>IsSubscribedToNewsletter:</strong> Indicates if the user is subscribed to newsletters.</li>
                <li><strong>IsAccountLocked:</strong> Flag indicating if the user's account is locked.</li>
                <li><strong>IsLoggedIn:</strong> Represents the login state of the user.</li>
            </ul>

            <h3>Methods</h3>
            <p>Functionalities provided to interact with and update user attributes.</p>
            <ul>
                <li>
                    <strong>UpdateProfile:</strong> Update user's profile information.
                    <pre><code>
UpdateProfile("John", "Doe", DateTime.Now.AddYears(-25), "path/to/profile.jpg", "Male");
                    </code></pre>
                </li>
                <li>
                    <strong>UpdateContactInfo:</strong> Update user's contact details.
                    <pre><code>
UpdateContactInfo("123 Main St", "Metropolis", "NY", "USA", "12345");
                    </code></pre>
                </li>
                <li>
                    <strong>UpdatePreferences:</strong> Update user preferences.
                    <pre><code>
UpdatePreferences("English", "UTC", "Dark");
                    </code></pre>
                </li>
                <!-- ... Other methods here ... -->
            </ul>

            <!-- Repeat the above structure for other methods -->
        </section>
    </main>
    <footer>
        <!-- Add footer content if needed -->
    </footer>
</body>
</html>