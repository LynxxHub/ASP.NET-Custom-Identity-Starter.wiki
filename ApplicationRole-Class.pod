<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ApplicationRole Documentation</title>
    <style>
        body {
            font-family: Arial, sans-serif;
        }
        code {
            background-color: #f4f4f4;
            padding: 5px;
            border-radius: 5px;
        }
        .section {
            margin-bottom: 20px;
        }
    </style>
</head>
<body>
    <h1>ApplicationRole Class Documentation</h1>
    
    <div class="section">
        <h2>Overview</h2>
        <p>
            The <code>ApplicationRole</code> class is a custom extension of the standard <code>IdentityRole</code>, providing additional functionality and attributes tailored for advanced use-cases.
        </p>
    </div>
    
    <div class="section">
        <h2>Attributes</h2>
        <ul>
            <li><code>Description</code>: A brief description of the role.</li>
            <li><code>DateCreated</code>: Automatically captures when the role was created.</li>
            <li><code>DateModified</code>: Tracks the latest modification timestamp for the role.</li>
            <li><code>IsActive</code>: A switch to toggle the role's status (active or inactive).</li>
        </ul>
    </div>
    
    <div class="section">
        <h2>Methods</h2>
        <ul>
            <li><code>Deactivate()</code>: Deactivates the role without deleting it.</li>
            <li><code>Activate()</code>: Reactivates a previously deactivated role.</li>
            <li><code>UpdateModifiedDate()</code>: Updates the modification timestamp to the current time.</li>
        </ul>
    </div>
    
    <div class="section">
        <h2>Usage Example</h2>
        <p>
            Creating a new role with a specific name:
            <br>
            <code>var role = new ApplicationRole("Admin");</code>
        </p>
        <p>
            Deactivating a role:
            <br>
            <code>role.Deactivate();</code>
        </p>
    </div>

</body>
</html>
