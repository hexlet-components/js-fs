<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-fs">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# js-fs

[![CI](https://github.com/hexlet-components/js-fs/actions/workflows/nodeci.yml/badge.svg)](https://github.com/hexlet-components/js-fs/actions/workflows/nodeci.yml)
[![Check](https://github.com/hexlet-components/js-fs/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/js-fs/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-fs), образовательного проекта.

## Зачем это нужно

Файловая система в памяти. Нужна там, где надо показать работу с файлами и каталогами, не трогая настоящий диск: тесты не оставляют мусора, а поведение одинаково на любой машине.

Реализованы привычные операции (`mkdirSync`, `touchSync`, `readdirSync`, `statSync` и другие), включая ошибки: попытка создать каталог внутри файла или удалить непустой каталог падает так же, как в настоящей системе.

## Install

```sh
npm install @hexlet/fs
```

## Usage example

```javascript
import HexletFs from '@hexlet/fs';
const fs = new HexletFs();

fs.mkdirSync('/opt');
fs.mkdirpSync('/etc/nginx/conf.d');
fs.rmdirSync('/opt');

fs.touchSync('/etc/nginx/nginx.conf');
fs.touchSync('/etc/hosts');
fs.unlinkSync('/etc/nginx/nginx.conf');

fs.readdirSync('/etc'); // ['nginx', 'hosts']
fs.statSync('/etc/hosts').isFile(); // true
fs.statSync('/etc/hosts').isDirectory(); // false
fs.statSync('/etc').isDirectory(); // true

fs.writeFileSync('/etc/hosts', 'localhost');
fs.readFileSync('/etc/hosts'); // 'localhost'

fs.copySync('/etc/hosts', '/etc/nginx');
fs.readdirSync('/etc/nginx'); // [ 'conf.d', 'hosts' ]
```

For more information, see the [Full Documentation](https://github.com/hexlet-components/js-fs/tree/master/docs)
