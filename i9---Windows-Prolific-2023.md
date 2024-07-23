# Atualização Windows Prolific Elgin i9 / i9 Full - Passo a Passo completo

## 1 - Atualizar o Windows Prolific

* 1.1 Acessar o gerenciador de dispositivos
* 1.2 Selecionar a impressora que está com a mensagem `This is not prolific...` com o botão direito, e selecionar a opção `Atualizar Driver`
<img width='500px' src='https://user-images.githubusercontent.com/78883867/229385066-5d91ae2b-222c-4592-9135-8cc94f6f1a96.png' />


* 1.3 Uma nova janela será aberta, selecionar `Procurar drivers no meu computador`
<img width='500px' src='https://user-images.githubusercontent.com/78883867/229385239-506ceaf1-d167-4c0b-aee2-18c09df903fe.png' />


* 1.4 Selecione a opção `Permitir que eu escolha em uma lista de drivers disponíveis em meu computador`
<img width='500px' src='https://user-images.githubusercontent.com/78883867/229385262-16652cda-116c-40dd-896e-af8095791f1b.png' />


* 1.5 Na página que aparecer, se a checkbox `Mostrar hardware compatível` estiver selecionada, desmarque a checkbox.
* 1.6 Na listbox `Fabricante` selecione `Prolific`, na listbox `Modelo` selecione `Prolific USB-to-Serial Comm Port. Versão: 3.8.40.0 [16/09/2022]` e clique em `Avançar` (**se não aparecer esse driver, pule para o [ITEM 2.6](https://github.com/ElginDeveloperCommunity/Impressoras/wiki/i9---Windows-Prolific-2023#2---teste-da-impressora-com-porta-com)**)

<img width='500px' src='https://user-images.githubusercontent.com/78883867/229385303-8e795233-d100-4f2f-ae14-2d6183c4be55.png' />


* 1.7 Aguarde e clique em `Fechar`
<img width='500px' src='https://user-images.githubusercontent.com/78883867/229385338-1703252b-11a3-4e9f-ae5d-daf2920c82ab.png' />


* 1.8 Agora no gerenciador de dispositivos a mensagem deveria mudar, mostrando a porta COM em que a impressora está conectada

![image](https://user-images.githubusercontent.com/78883867/229385364-cce71448-b0aa-452f-b874-a2c08e0e488f.png)



## 2 - Teste da Impressora com Porta COM

2.1 - Abra o `Elgin Utility` que pode ser baixado [aqui](https://github.com/ElginDeveloperCommunity/Impressoras/blob/master/Impressoras%20N%C3%A3o%20Fiscais/Utilit%C3%A1rios%20Elgin/i9/Utilit%C3%A1rios/ELGINUtilitySetup%20V1.2.2.28.exe)

![image](https://github.com/user-attachments/assets/a8bb669a-4fab-4de6-9f18-e98a3185a9cd)


2.2 - Clique em `Adicionar Impressora`

![image](https://user-images.githubusercontent.com/78883867/229385854-623ad4d3-a40a-4f4f-bc88-d50ac4791d3e.png)

2.3 - Selecione a Impressora e a porta COM que aparece no gerenciador de dispositivos e clique em `OK`

![image](https://user-images.githubusercontent.com/78883867/229385924-391650a9-2a74-4f9d-9f40-cd12743f41a7.png)

2.4 - Clique em `Teste de conexão`

![image](https://user-images.githubusercontent.com/78883867/229385945-c1db5796-3278-4807-92b0-7aae7e2f534b.png)

2.5 - Se aparecer a mensagem "Conexão bem sucedida", parabéns, você atualizou o seu Windows prolific com sucesso!

![image](https://user-images.githubusercontent.com/78883867/229385958-c6bd6bed-b212-4492-a0d7-27c3c944400b.png)


**2.6 - Atenção! Caso não consiga localizar a impressora pelo Utility, utilizando o driver prolific, refaça o procedimento [do item 1.1 até o 1.5](https://github.com/ElginDeveloperCommunity/Impressoras/wiki/i9---Windows-Prolific-2023#1---atualizar-o-windows-prolific)** e na hora de selecionar o driver, selecione o driver da Microsoft conforme o print abaixo.

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/548dbed3-0471-4481-a6df-694d32813d58)

2.7 - Com a mudança, a impressora irá subir com esse nome em portas COM, aí é só acessar novamente pelo Utility e tentar trocar para comunicação USB

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/85acaa8e-0de2-4125-8115-de0d8b581ef4)


## 3 - Mudar Impressora para Porta USB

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


## 4 - Teste da Impressora por Spooler
4.1 - Acesse o `Painel de Controle`

4.2 - Em `Hardware e Sons` selecione `Exibir impressoras e dispositivos`
![image](https://user-images.githubusercontent.com/78883867/229386102-5bad556f-00e4-4dbb-af47-dc422c213249.png)

4.3 - Selecione `Impressoras e Scanners`

![image](https://user-images.githubusercontent.com/78883867/229386119-be51e355-14cb-45a5-8b6a-a15343339ab5.png)

4.4 - A sua impressora já deve aparecer nas opções, selecione a impressora

![image](https://user-images.githubusercontent.com/78883867/229386137-a025ce18-4fd1-498e-90ae-da92d6b043f2.png)

4.5 - Clique em `Imprimir página de teste`

![image](https://user-images.githubusercontent.com/78883867/229386155-82e18a71-87d3-4618-8279-baddeccbb88d.png)


### [VOLTAR AO INÍCIO](https://github.com/ElginDeveloperCommunity/Impressoras/wiki/i9---Windows-Prolific-2023#1---atualizar-o-windows-prolific)
