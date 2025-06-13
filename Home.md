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
Database.setType(Database.MySQL);
```

Or with configurations file:
```javascript
/* With import */
import MyConfig from './config.json' with { type: 'json' };
Database.setConfig(MyConfig );

/* With file */
Database.setConfig('./config.json');

/* Set type without config, because it's already imported */
Database.setType(Database.MySQL);
```

Or detailled:
```javascript
Database.setType(Database.MySQL, {
    Hostname:   'localhost',
    Port:       3306,
    Username:   'root',
    password:   '',
    Database:   'test'
});
```