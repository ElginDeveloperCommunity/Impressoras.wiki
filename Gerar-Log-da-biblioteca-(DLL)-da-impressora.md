## LOG da biblioteca no Windows

Para gerar o log da biblioteca no Windows, vá na pasta em que seu sistema carrega a biblioteca, e crie um arquivo chamado Log.txt

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/36428530-a506-4aca-8998-e434936780ce)

Em seguida, pesquise na barra do Windows por "Variaveis de Ambiente", e clique em "NOVO"

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/56691c28-326d-4fae-8027-9cb77c8f2b7d)

Em "Nome da Váriavel" coloque "E1_LOG" (em letras maiusculas mesmo). Em seguida, clique em "Procurar Arquivo" e indique o arquivo "Log.txt" que criou na pasta da dll. Com isso, irá ficar preenchido o campo "Valor da Váriavel". Agora é só clicar em OK

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/4dab6af9-08fc-49bd-aae3-0a060dd81656)

Agora, abra novamente (precisa reiniciar se ja estava aberto) o sistema e faça uma nova consulta na impressora, e veja se o arquivo foi alimentado com sucesso com o log da dll...

## LOG da biblioteca no Linux

Para gerar o log da biblioteca E1_Impressora.so no Linux, use o comando abaixo, seguido do caminho que é para ser gerado o arquivo .texto (lembrando que o caminho nao deve ter espaços):

_export E1_LOG=caminho_da_pasta/nome_do_arquivo.txt_

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/727dba9d-79fe-4d51-957a-28d26ac372f4)

Obs: 

E1_LOG = Usada para definir o caminho de um arquivo para gravação do log

E1_LOG_PATH = Usada para definir uma pasta para gerar logs separados por dia

`FAQ criada em 24/06/24 por R.S`
