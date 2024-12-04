Esse passo a passo tem como intuito ajudar os clientes a configurar a impressora como USB nativo, ou virtualizar porta COM. 

## 1 - INSTALAÇÃO UTILITY
1.1 Baixe e instale como administrador o `Elgin Utility` clicando [aqui](https://github.com/ElginDeveloperCommunity/Impressoras/blob/master/Impressoras%20N%C3%A3o%20Fiscais/Utilit%C3%A1rios%20Elgin/i9/Utilit%C3%A1rios/ELGINUtilitySetup%20V1.2.2.28.exe)

![image](https://github.com/user-attachments/assets/a8bb669a-4fab-4de6-9f18-e98a3185a9cd)


1.2 - Clique em `Adicionar Impressora`

![image](https://user-images.githubusercontent.com/78883867/229385854-623ad4d3-a40a-4f4f-bc88-d50ac4791d3e.png)

1.3 - Selecione a Impressora e a porta COM que aparece no gerenciador de dispositivos (se estiver como USB, selecione USB) e clique em `OK`

![image](https://user-images.githubusercontent.com/78883867/229385924-391650a9-2a74-4f9d-9f40-cd12743f41a7.png)

1.4 - Clique em `Teste de conexão`

![image](https://user-images.githubusercontent.com/78883867/229385945-c1db5796-3278-4807-92b0-7aae7e2f534b.png)

1.5 - Se aparecer a mensagem "Conexão bem sucedida", a impressora esta respondendo corretamente. Siga para os passos de mudança de porta de sua escolha

![image](https://user-images.githubusercontent.com/78883867/229385958-c6bd6bed-b212-4492-a0d7-27c3c944400b.png)

.
## 2 - MUDAR DE USB PARA SERIAL VIRTUAL
2.1 - Execute o [Elgin Utility](https://github.com/ElginDeveloperCommunity/Impressoras/tree/master/Impressoras%20N%C3%A3o%20Fiscais/Elgin/i9/Utilit%C3%A1rios)

2.2 - Selecione a Impressora como Porta USB

![image](https://github.com/user-attachments/assets/96557e6b-70e8-449a-9042-198cd32a56bd)

2.3 - Selecione o botão `Configurações avançadas`

![image](https://github.com/user-attachments/assets/7b3b6135-51ca-4499-99f8-f5acf4975375)

2.4 - Uma nova janela será aberta, agora selecione `Configurações Porta USB`

![image](https://user-images.githubusercontent.com/78883867/229386055-39dff193-4625-4df8-ae1a-c9030a90cefd.png)

2.5 - Outra janela será aberta, selecione a opção `Porta Serial Virtual` e clique em `Configurações`

![image](https://github.com/user-attachments/assets/4f089473-bae3-4a53-8a5c-7b4355a812ca)

2.6 - Você irá ouvir um beep da impressora e uma message box dirá `Configurado com sucesso. Reinicie a impressora`
![image](https://user-images.githubusercontent.com/78883867/229386078-f165b8c4-d88e-47f9-accf-effdadad9e4f.png)

2.7 - Após reiniciar, abra o gerenciador de dispositivos e verifique se a sua impressora aparece em PORTAS COM E LPT, e confirme o número da porta que a mesma assumiu no gerenciador. Aparecendo, sua impressora está com a porta virtualizada!

.

## 3 - MUDAR DE SERIAL VIRTUAL PARA USB

3.1 - Execute o [Elgin Utility](https://github.com/ElginDeveloperCommunity/Impressoras/tree/master/Impressoras%20N%C3%A3o%20Fiscais/Elgin/i9/Utilit%C3%A1rios)

3.2 - Selecione a Impressora como Porta COM

![image](https://user-images.githubusercontent.com/78883867/229386000-a683038d-26b0-4c99-92a1-df6582da0139.png)

3.3 - Selecione o botão `Configurações avançadas`

![image](https://user-images.githubusercontent.com/78883867/229386024-060ebdbb-c142-437e-9824-975ce1aa3027.png)

3.4 - Uma nova janela será aberta, agora selecione `Configurações Porta USB`

![image](https://user-images.githubusercontent.com/78883867/229386055-39dff193-4625-4df8-ae1a-c9030a90cefd.png)

3.5 - Outra janela será aberta, selecione a opção `USB` e clique em `Configurações`

![image](https://user-images.githubusercontent.com/78883867/229386068-0145a3e0-fa1d-40d4-899c-a52f6d626563.png)

3.6 - Você irá ouvir um beep da impressora e uma message box dirá `Configurado com sucesso. Reinicie a impressora`
![image](https://user-images.githubusercontent.com/78883867/229386078-f165b8c4-d88e-47f9-accf-effdadad9e4f.png)

3.7 - Desligue e ligue a impressora para que ela seja reiniciada

3.8 - Observando no Gerenciador de Dispositivos, você irá perceber que a impressora estará na a aba `Controlador USB (barramento serial universal)`

![image](https://user-images.githubusercontent.com/78883867/229386091-e006327e-f70d-4823-b3bb-f73799dd8b26.png)


## 4 - TESTE IMPRESSORA VIA SPOOLER
4.1 - Acesse o `Painel de Controle`

4.2 - Em `Hardware e Sons` selecione `Exibir impressoras e dispositivos`
![image](https://user-images.githubusercontent.com/78883867/229386102-5bad556f-00e4-4dbb-af47-dc422c213249.png)

4.3 - Selecione `Impressoras e Scanners`

![image](https://user-images.githubusercontent.com/78883867/229386119-be51e355-14cb-45a5-8b6a-a15343339ab5.png)

4.4 - A sua impressora já deve aparecer nas opções, selecione a impressora

![image](https://user-images.githubusercontent.com/78883867/229386137-a025ce18-4fd1-498e-90ae-da92d6b043f2.png)

4.5 - Clique em `Imprimir página de teste`

![image](https://user-images.githubusercontent.com/78883867/229386155-82e18a71-87d3-4618-8279-baddeccbb88d.png)

4.6 - Caso seja impresso, sua impressora esta funcionando corretamente. Caso apresente erro, remova os drivers e refaça os passos novamente! 

.
.
`FAQ criada em 12/24 por R.S`