# Desativar logs no terminal (Linux)

Este procedimento remove as mensagens de log exibidas no terminal pela aplicação.

## 1. Criar o arquivo de configuração

Crie um arquivo chamado:

```
e1.conf
```

## 2. Conteúdo do arquivo

Coloque exatamente isto dentro do arquivo:

```json
{
  "log": {
    "enabled": false
  }
}
```

## 3. Onde colocar o arquivo

O arquivo `e1.conf` pode ficar em um destes locais:

- Na mesma pasta do executável da aplicação **ou**
- Na pasta:
  ```
  /etc
  ```

## 4. Resultado

Após o arquivo estar em um desses locais, a aplicação irá iniciar com os logs desativados e não exibirá mais mensagens no terminal.