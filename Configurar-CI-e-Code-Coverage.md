## Travis.CI

http://docs.travis-ci.com/user/languages/javascript-with-nodejs/

----

## Codeship

----

## Coveralls.io (code coverage)

> Usando travis.ci e https://github.com/cainus/node-coveralls

Primeiro de tudo é necessário criar um arquivo `.coveralls.yml`, com o seguinte conteúdo:
 ```yml
repo_token: [TOKEN DO SITE DO COVERALLS.IO]
```

Depois, instale o módulo no seu projeto:
```
npm install coveralls --save-dev
```

Se estiver usando `mocha`, instale também esse módulo:
```
npm install mocha-lcov-reporter --save-dev
```

Adicione à diretiva "scripts" do package.json:
```
"coverage": "istanbul cover _mocha tests/**/*.js -- --timeout 25600",
"coveralls": "cat ./coverage/lcov.info | ./node_modules/coveralls/bin/coveralls.js"
```

Para gerar o `coverage`, execute:
```
npm run coverage
```

Após gerar o `coverage` com o `istanbul`, rodar o comando abaixo para enviar ao coveralls (**NA BRANCH MASTER**):
```
npm run coveralls
```

Após isso, pode remover o diretório `coverage` e o arquivo `.coveralls.yml`.

----

## Coveralls + CircleCI

Instalar mesmas dependências acima, usadas para o travis;

Gerar o coverage com o istanbul;

criar um arquivo circle.yml na raiz do projeto, com o conteúdo:

```
machine:
  environment:
    COVERALLS_REPO_TOKEN: <chave_do_coveralls>
  node:
    version: 4.2.2

test:
  post:
    - cat ./coverage/lcov.info | ./node_modules/coveralls/bin/coveralls.js
```

A versão do Node depende do que você vai precisar no momento. Se não passar a versão, o CircleCI vai usar a versão 0.10.

---

## Code Climate (climate e code coverage)

Para fazer o Code Climate funcionar, só precisa logar no site <https://codeclimate.com> e adicionar seu repositório.

Para funcionar o code coverage, precisa configurar pelo Travis: http://docs.travis-ci.com/user/code-climate/

Não esquecer de adicionar no `before_install` do travis.yml o pacote `codeclimate-test-reporter` para ser instalado globalmente.

---

**Exemplo do .travis.yml, com coverage no coveralls e code climate:***

```yml
language: node_js
node_js:
  - "0.12"

before_install:
  - "npm i -g gulp mocha codeclimate-test-reporter"
  - "npm i --save coveralls mocha-lcov-reporter"

addons:
  code_climate:
    repo_token: 667c1...
  coveralls:
    repo_token: sdo3...

after_script:
  - "cat ./coverage/lcov.info | codeclimate"
  - "cat ./coverage/lcov.info | ./node_modules/coveralls/bin/coveralls.js"
```

---

## Exemplo do `gulpfile.js` para os testes

```js
'use strict';

var gulp = require( 'gulp' );
var mocha = require( 'gulp-mocha' );
var istanbul = require( 'gulp-istanbul' );

var testFiles = './test/*.js';
var coreFiles = './lib/*.js';
var allFiles = [ testFiles, coreFiles ];

gulp.task( 'test', function( cb ) {
  process.env.NODE_ENV = 'test';
  gulp.src( allFiles )
    .pipe( istanbul() )
    .pipe( istanbul.hookRequire() )
    .on( 'finish', function() {
      gulp.src( testFiles )
      .pipe( mocha() )
      .pipe( istanbul.writeReports() )
      .on( 'end', cb );
    });
});

gulp.task( 'default', function() {
  gulp.watch( allFiles, [ 'test' ] );
});
```