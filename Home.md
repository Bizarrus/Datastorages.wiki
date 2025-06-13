# Installation
> `npm install --save datastorages`

# Usage
```javascript
import Database from 'datastorages';
```

```javascript
Database.setType(<type>, <config>);
```

```javascript
Database.setType(Database.MySQL, {
    Hostname:   'localhost',
    Port:       3306,
    Username:   'root',
    password:   '',
    Database:   'test'
});
```