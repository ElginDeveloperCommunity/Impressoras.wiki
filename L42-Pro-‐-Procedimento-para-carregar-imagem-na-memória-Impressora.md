Procedimento para carregar imagem na memória Impressora L42PRO (somente para linguagem EPL)

IMPORTANTE: A imagem a ser carregada na memória da impressora deve ser do tipo “.PCX”, e deve ser monocromática, ou seja, 2 cores somente.

1- Antes de enviar a imagem para a memória da impressora, deve-se conhecer qual o seu tamanho em Bytes. Para fazer isto, abra o Windows Explorer, clique com o botão direito no arquivo e vá em “Propriedades”.

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/115722b3-dab3-44b8-a1e9-e68676ec2d28)


2- Agora criar um arquivo com extensão .TXT que “prepara” a impressora para receber a imagem:

Com este arquivo a imagem será armazenada na RAM:
     GK"CHT"
     GM"CHT"916

3- Enviar o arquivo com extensão .TXT para a impressora. A seguir temos um exemplo utilizando o programa L42 Pro Utility, e será usada a porta USB:

3.1 Na aba “Ajustes” clique em “Receber”.

3.2 Na aba “Comandos”, clique em “Carregar Arquivo” e selecione o arquivo criado anteriormente, você verá a tela abaixo:

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/fc91d9a1-3922-4291-b088-1788c331b21f)

3.3 Agora envie o arquivo para a impressora, clicando em “Enviar”:

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/b2507ccc-9108-4b3e-97f1-053c7e4074c1)

4- Enviar agora o arquivo de imagem (.PCX) para a impressora. Veja o exemplo a seguir:
4.1 Marque a opção “Enviar Arquivo para impressora”

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/aed19919-ae8a-481d-9325-300f24a9a182)


4.2 Clique em “Carregar Arquivo”, selecione o arquivo e clique em “ABRIR"

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/cbbd6177-0703-47cf-a58f-f51ca7784a7d)

5- A imagem já está carregada na memória da impressora. Agora basta criar o arquivo de impressão (.TXT) que “chama” a imagem e a imprime na posição desejada, e enviá-lo à impressora. Veja o exemplo de arquivo de impressão do tipo .TXT:

Com este arquivo será impressa a imagem armazenada na memória Flash da L42PRO
     N
     R0,0
     Q240,24
     ZT
     JF
     A65,5,0,1,2,3,N,"IMPRIME TESTE"
     GG65,40,"CHT"
     P1

6- Desmarque a opção “Enviar arquivo para impressora” e clique em “Enviar”. Você obterá a impressão como o exemplo abaixo:

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/1e1737c0-8ef1-4344-9dea-c38680cea8fc)


![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/8c9e846a-415b-4337-8745-fbf5bb4565c6)



