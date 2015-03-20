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

## Code Climate (climate e code coverage)

Configurar pelo Travis: http://docs.travis-ci.com/user/code-climate/
