Olá parceiro Elgin Bematech, essa macro ensina como realizar a instalação das impressoras MP-4200 TH (serve também para o modelo MP-4200 ADV) via [cabo de rede](https://github.com/ElginDeveloperCommunity/Impressoras/wiki/MP%E2%80%904200-TH-%E2%80%90-Instalar-impressora-no-Windows#instala%C3%A7%C3%A3o-via-rede) e também via [USB](https://github.com/ElginDeveloperCommunity/Impressoras/wiki/MP%E2%80%904200-TH-%E2%80%90-Instalar-impressora-no-Windows#instala%C3%A7%C3%A3o-via-cabo-usb). É possive também verificar os [possíveis erros](https://github.com/ElginDeveloperCommunity/Impressoras/wiki/MP%E2%80%904200-TH-%E2%80%90-Instalar-impressora-no-Windows#possiveis-erros-ao-realizar-a-impress%C3%A3o-via-usb) no momento de realizar a impressão.


## Instalação via cabo USB

1 - Para instalar a impressora no sistema operacional Windows, precisa baixar o [driver spooler](https://github.com/ElginDeveloperCommunity/Impressoras/blob/master/Impressoras%20N%C3%A3o%20Fiscais/Utilit%C3%A1rios%20Bematech/MP-4200%20TH/Drivers/Spooler_Bematech/DriverSpoolerGeralBematech_V5.0.0.4.zip)

![image](https://github.com/user-attachments/assets/58c9750a-f0fa-4691-b036-5e1ea4d6676b)

2 - Extraia o arquivo, e execute como administrador a versão de acordo com o seu sistema operacional (X86 ou X64)

3 - Ao abrir o instalador, clique em "Instalar". Em seguida, se a impressora estiver conectada ao PC como USB e sendo reconhecida corretamente, irá aparecer a imagem abaixo para instalar como interface USB. Basta clicar em "Instalar Impressora".

![image](https://github.com/user-attachments/assets/9eb3c08f-8abc-4136-8c73-5a671a109c6b)

4 - Em seguida, irá aparecer o mapeamento dos drivers, e pode ser que apareça como não respondendo. Mas é só aguardar enquanto o processo é finalizado

![image](https://github.com/user-attachments/assets/e3e5d230-24ba-4fc4-b095-b7497a1a3dc2)

5 - Ao finalizar, irá aparecer uma mensagem para imprimir uma pagina de testes. Clique em "Sim" e confirme se a impressão foi realizada com sucesso.

![image](https://github.com/user-attachments/assets/315f993e-184a-4b30-bf54-6da1e26142ff)



## Instalação via REDE

1 - Para instalar a impressora em rede no sistema operacional Windows, precisa baixar o [driver spooler](https://github.com/ElginDeveloperCommunity/Impressoras/blob/master/Impressoras%20N%C3%A3o%20Fiscais/Utilit%C3%A1rios%20Bematech/MP-4200%20TH/Drivers/Spooler_Bematech/DriverSpoolerGeralBematech_V5.0.0.4.zip)

![image](https://github.com/user-attachments/assets/58c9750a-f0fa-4691-b036-5e1ea4d6676b)

2 - Extraia o arquivo, e execute como administrador a versão de acordo com o seu sistema operacional (X86 ou X64)

3 - Ao abrir o instalador, selecione o modelo da impressora, clique em "Continuar", selecione a opção "Ethernet" e em seguida "Localizar Impressora". 

_Atenção! A impressora precisa estar com o cabo de rede conectado, e na mesma faixa de IP da rede do computador para funcionar corretamente _

![image](https://github.com/user-attachments/assets/6cff4d7b-9ba6-4f23-a7bd-725952995633)

4 - Ao clicar em "Procurar", será localizado o IP da impressora. Basta clicar em "OK".

     Caso queira alterar o IP da impressora, basta modificar ao lado direito, clicar em "Atualizar" e depois "OK".

![image](https://github.com/user-attachments/assets/31f23224-ded5-4831-870b-f58ce00b64fd)

5 - Após reconhecer o IP, basta clicar em "Instalar Impressora"

![image](https://github.com/user-attachments/assets/d3683124-2c4e-4870-b885-5afe8c3c41ba)

6 - Caso apareça essa mensagem, clique em "OK"

![image](https://github.com/user-attachments/assets/06b75cf2-9c97-474b-8f8e-5d17dfc18140)

7 - Ao finalizar, aparecerá uma mensagem para imprimir uma pagina de teste. Clique em "Sim" e confirme se a impressão foi realizada com sucesso.

![image](https://github.com/user-attachments/assets/07b5fb50-21e2-4cd4-b4db-5840e89ee6a0)


## Possiveis erros ao realizar a impressão via USB

Caso não seja realizado a impressão no momento da pagina de testes, verifique os seguintes pontos

* Verifique se possui papel na impressora
* Verifique se a impressora esta ligada e se o cabo USB está conectado
* Troque o cabo USB de porta no computador
* Troque o cabo USB por um novo e confirme se o erro permanece
* Remova tudo e faça uma nova instalação. Se persistir, faça o teste em um outro computador.


## Possiveis erros ao realizar a impressão via REDE

Caso não seja realizado a impressão no momento da pagina de testes, verifique os seguintes pontos

* Verifique se possui papel na impressora
* Verifique se a impressora esta ligada e se o cabo de rede está conectado
* Verifique se a impressora e o computador estão na mesma faixa de IP na rede
* Abre o CMD no Windows e envie um comando "ping + IP" e verifique se há perdas no envio dos pacotes. Caso sim, pode ser algo relacionado ao ambiente de rede ou cabo com problemas. Aí precisa ser verificado com a infra do local.
* * Remova tudo e faça uma nova instalação. Se persistir, faça o teste em um outro computador.


`FAQ criada em 19/07/24 por R.S`

