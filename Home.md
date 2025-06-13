# Installation
> `npm install --save datastorages`

# Usage
```javascript
import Database from 'datastorages';

Database.setType(<type>, <config>);

Database.setType(Database.MySQL, {
    Hostname:   'localhost',
    Port:       3306,
    Username:   'root',
    password:   '',
    Database:   'test'
});
```