# Travis.CI

----

# Codeship

----

# Coveralls.io (code coverage)

> Usando travis.ci e https://github.com/cainus/node-coveralls

Primeiro de tudo é necessário criar um arquivo `.coveralls.yml`, com o seguinte conteúdo:
 ```yml

```

Depois, instale o módulo no seu projeto:
```
npm install coveralls --save
```

Se estiver usando `mocha`, instale também esse módulo:
```
npm install mocha-lcov-reporter --save 
```

Após gerar o `coverage` com o `istanbul` (ver gulpfile.js), rodar o comando:
```
cat ./coverage/lcov.info | ./node_modules/coveralls/bin/coveralls.js
```

Após isso, pode remover o diretório `coverage` e o arquivo `.coveralls.yml`.

----

# Code Climate (climate e code coverage)
