Para instalar a impressora via CUPS no linux, é importante que a mesma esteja com a versão de Firmware V1.00.16 ou superior, e que esteja como USB nativa para que tenha um bom comportamento na impressão. 

Para atualizar o firmware da impressora, o mais indicado é que seja enviado para uma assistencia técnica. Mas caso queira arriscar por conta, [clique aqui](https://github.com/ElginDeveloperCommunity/Impressoras/tree/master/Impressoras%20N%C3%A3o%20Fiscais/Utilit%C3%A1rios%20Bematech/MP-4200%20HS/Firmware) e baixe o firmware.

Para colocar a impressora HS como USB nativa, [clique aqui!](https://github.com/ElginDeveloperCommunity/Impressoras/wiki/MP4200%E2%80%90HS-%E2%80%90-Virtualizar-porta-COM#usb-nativa)

Caso sua impressora já esteja atualizada e com USB nativa, siga os proximos passos...

_ATENÇÃO! Nesse passo a passo foi utilizado o Linux Ubuntu 22.04 como exemplo. Pode ser que em outras versões, os comandos sejam um pouco diferentes para execução..._

1 - Baixe e extraia o [driver CUPS](https://github.com/ElginDeveloperCommunity/Impressoras/blob/master/Impressoras%20N%C3%A3o%20Fiscais/Utilit%C3%A1rios%20Bematech/MP-4200%20HS/Drivers/linux/elgin_linux_driver_v1.2.5.zip) da impressora. 

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/372614e0-4ad1-43c9-a48c-209a846910c5)

2 - Após extrair, abra o terminal do Linux e vá ate a pasta e localize o arquivo "Install". Execute via comando "sudo ./install" para realizar a instalação do CUPS.

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/d2590396-baf8-4840-a12c-51f1d00a9cf5)

3 - Se sucesso, abra o navegador e digite o endereço de IP que for gerado ao final da execução. Clique em "Administração" e em seguida "Adicionar Impressora"

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/616c9b6c-f02a-49cc-b5c1-66c765b6cd98)

4 - Quando a impressora esta com a USB nativa, ela aparece automaticamente para ser selecionada em "impressoras Locais". Marque o modelo e clique em "Continuar"

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/78572de6-b578-4763-b1da-13a65636f2cf)

5 - Na pagina seguinte também clique em "Continue"

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/3cb4cf13-d8c7-4fb8-b994-79d696d888ac)

6 - Clique novamente no modelo e em seguida "Adicionar Impressora". Com isso, sua impressora estará instalada. 

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/3c9282d1-5566-42e0-9a9c-7842744b0ac1)

7 - Para testes, selecione no menu superior a opção "Impressoras" e depois clique no modelo instalado

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/0412ad7c-7574-4bd0-b14b-5351a175ac8b)

8 - Selecione a opção "Imprimir página de teste". Se sua impressora estiver OK e a instalação ocorrer com sucesso, será impresso uma pagina de teste do Linux. Caso apresente algum erro, revise os passos anteriores...

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/639370f1-a5e1-4889-8191-5c2170bf879b)


`FAQ criada em 04/06/24 por R.S`







