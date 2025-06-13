# Installation
> `npm install --save datastorages`

# Usage
Import the Datastorages-API in your project:
```javascript
import Database from 'datastorages';
```

And set your Database-Type (optional: With their config):
```javascript
Database.setType(<type>, <config>);
```

Example for **MySQL**:
```javascript
Database.setType(Database.MySQL, {
    Hostname:   'localhost',
    Port:       3306,
    Username:   'root',
    password:   '',
    Database:   'test'
});
```