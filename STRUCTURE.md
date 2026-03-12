# Parish Project - Recommended File Structure

## Project Organization

```
parish/
├── config/                      # Configuration files
│   ├── database.php            # Database connection configuration
│   └── config.php              # General application configuration
│   
├── database/                   # Database-related files
│   ├── Connection.php          # Database connection class
│   ├── migrations/             # Database migrations
│   └── schema.sql              # Database schema
│   
├── src/                        # Source code (main application logic)
│   ├── Models/                 # Data models
│   │   ├── Model.php           # Base model class
│   │   └── [YourModels].php    # Specific model classes
│   │   
│   ├── Controllers/            # Request handlers
│   │   ├── BaseController.php  # Base controller class
│   │   └── [YourControllers].php
│   │   
│   ├── Services/               # Business logic services
│   │   └── [YourServices].php
│   │   
│   └── Utils/                  # Utility functions and helpers
│       └── Helper.php
│   
├── public/                     # Publicly accessible files
│   ├── index.php               # Application entry point
│   ├── css/                    # Stylesheets
│   ├── js/                     # JavaScript files
│   └── images/                 # Images and assets
│   
├── views/                      # HTML templates
│   ├── layout.html             # Master layout template
│   ├── header.html
│   ├── footer.html
│   └── [page-specific].html
│   
├── routes/                     # Route definitions
│   └── web.php                 # Web routes
│   
├── logs/                       # Application logs (add to .gitignore)
├── .gitignore                  # Git ignore rules
├── composer.json               # PHP dependencies (optional)
├── README.md                   # Project documentation
└── index.php                   # (Optionally in root as entry point)
```

## Naming Conventions

- **Classes**: PascalCase (e.g., `UserModel`, `AuthController`)
- **Functions/Methods**: camelCase (e.g., `getUserById()`, `createNewPost()`) 
- **Constants**: UPPER_SNAKE_CASE (e.g., `DB_HOST`, `MAX_UPLOAD_SIZE`)
- **Files**: PascalCase for classes (e.g., `User.php`), lowercase for views (e.g., `user-list.html`)

## Best Practices

1. **Separation of Concerns**: Keep models, controllers, and views separate
2. **Database**: Isolate all database operations in dedicated connection and migration files
3. **Reusability**: Use base classes (BaseController, Model) to reduce code duplication
4. **Configuration**: Store all configuration in the `config/` folder, not scattered throughout the code
5. **Version Control**: Use `.gitignore` to exclude sensitive files and logs
6. **Documentation**: Keep inline comments and update README.md regularly