Segue abaixo passo a passo para instalação da impressora I8 na rede

Você irá precisar da [impressora instalada](https://github.com/ElginDeveloperCommunity/Impressoras/blob/master/Impressoras%20N%C3%A3o%20Fiscais/Elgin/i8/Drivers/Elgin_i8_Windows_Driver_v7.1.7.zip) e do [Utility](https://github.com/ElginDeveloperCommunity/Impressoras/blob/master/Impressoras%20N%C3%A3o%20Fiscais/Elgin/i8/Utilit%C3%A1rios/i8_Printer%20Test%20V3.2.rar) dela para realizar a configuração

Caso já tenha os dois, execute o Utility (Pos Printer), selecione o metodo de comunicaçao configurada (USB ou COM Virtual) e clique em ADVANCED

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/6fa0f1dc-41fe-4581-8813-d888101a63bf)

Selecione a opção SET NET

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/eff85079-34e7-44da-9010-bc627a35f027)

Inserir o IP e Gateway a ser utilizado e clicar em SET ALL

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/d03a5a75-6601-408b-baf8-5de6c706ce9d)

Após clicar em Set All, a impressora irá emitir o beep. REINICIE A IMPRESSORA. Em seguida, pode pingar o IP ou imprimir um autoteste novamente para confirmar.

Depois basta adicionar uma porta TCP/IP nas propriedades da impressora e digitar o IP que você configurou na impressora.

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/dcb52cff-edae-4669-9d35-5ee4fb1b77ec)

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/e80a2935-642d-4e2d-94e8-8db2dce9e1b1)

Aplicar a porta IP adicionada e desconectar o cabo USB e enviar uma página de teste

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/360ecc9a-b18a-481f-9694-adc1862c7844)

*Para fixar o IP na impressora, após realizar as configurações acima, abra um navegador (o computador precisa estar na mesma rede e faixa de IP) e digite o IP atribuido a impressora.

Em seguida, marque a opção como IP fixo e preencha com as informações da sua rede e IP fixo desejado

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/cdc58b4a-c875-426e-bb7c-bf3681a86a54)

Alerta!!! Não utilize IP proximo da faixa de DHCP (ex: 104), pois quando possui celulares conectados na mesma rede, o celular pode ocupar o IP antes da impressora e dar conflito na impressão

`FAQ criada em 10/08/23  por R.S`

