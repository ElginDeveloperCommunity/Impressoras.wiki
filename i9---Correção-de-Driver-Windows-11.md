Ao utilizar impressora Elgin/Bematech em ambiente Windows 11, caso seja apresentado o problema **PL2303TA DO NOT SUPPORT WINDOWS 11 OR LATER, PLEASE CONTACT YOUR SUPPLIER**, via Gerenciador de dispositivos, realize o procedimento abaixo.

<img src="https://user-images.githubusercontent.com/78883867/206698118-4fabd52d-7409-4db6-96f4-89fe62ad93e4.png" alt="Error" width="800">

Efetue a instalação do driver [PL2303v206.exe](https://github.com/ElginDeveloperCommunity/Impressoras/blob/master/Impressoras%20N%C3%A3o%20Fiscais/Elgin/i9/Drivers/Driver%20i9%20Serial%20Virtual%20Windows%2011.zip), assim, a porta serial virtualizada ("COM"), será criada com a versão de driver "3.8.39.0".zip

Caso após a instalação do driver [PL2303v206.exe](https://github.com/ElginDeveloperCommunity/Impressoras/blob/master/Impressoras%20N%C3%A3o%20Fiscais/Elgin/i9/Drivers/Driver%20i9%20Serial%20Virtual%20Windows%2011.zip), a correção não seja realizada automaticamente, selecione a porta da impressora (com problema), com o botão direito > "Atualizar driver" > "Procurar drivers no meu computador" > "Permitir que eu escolha (...)" > selecione "Prolific USB-to-Serial Comm Port Versão: 3.8.39.0 [08/01/2021]" e prossiga.

![SelectDriver](https://user-images.githubusercontent.com/78883867/206698554-9a98fafd-88d5-4123-a60b-75d8c6f4c7ff.png)
