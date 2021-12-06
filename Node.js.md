Способы включить модуль в код:
```
1. File
const utils = require('./utils.js');
2. Node API:
const fs = require('fs');
3. npm module:
const chalk = require('chalk);
```

Экспорт из файла:
```
const name = 'Alice';
module.exports = name;
```


Write to files and append:
```
fs.writeFileSync('notes.txt', 'Hi there!\n');
fs.appendFileSync('notes.txt', 'This is my Node.js Project');
```

Work with npm
```
npm init // create package.json
npm install validator // install validator package
```
