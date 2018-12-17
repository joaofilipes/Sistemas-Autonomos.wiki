# Car Behavioral Clonning

Nesse relatório será descrito o passo a passo para a criação de um ambiente de trabalho em uma interface ROS, utilizando o Terminal do sistema operacional Ubuntu Linux 16. Com esse ambiente será possível modelar e criar uma rede neural para atuar no Jaguar utilizando as câmeras presentes nele, o que permitirá que o mesmo funcione de forma autônoma, sem a influência contínua de um usuário.

## 1. Rede Wireless + Câmeras

### 1.1. Consultar o manual de operação dos switches, antena, módulos IP e câmeras para melhor entendimento dos dispositivos.

Os dispositivos foram estudados e, através dos manuais, foi possível visualizar os parâmetros necessários para a configuração dos dispositivos, assim como para entender como que eles funcionam e interagem entre si. Todos os manuais necessários estão em "code" nesse relatório.

### 1.2. Configurar rede com IP estático dos dispositivos conforme manual do jaguar

Para configurar IP estático será necessário baixar o programa IPUtility (http://www.intelbras.com.br/empresarial/monitoramento/softwares-aplicativos/intelbras-ip-utility).

Ao abrir o programa, a seguinte tela irá aparecer:

![iputility](https://user-images.githubusercontent.com/33531750/50047696-7d147600-0099-11e9-9834-761425d39f1e.PNG)

Nela serão detectados automaticamente os dispositivos presentes na rede, assim sendo possível também definir um IP estático para esses dispositivos, simplesmente clicando com o botão direito do mouse no dispositivo e selecionando a opção de alterar o IP.

### 1.3. Testar cada câmera isoladamente

Para testar as câmeras isoladamente é só inserir o IP que fora definido diretamente no navegador que estiver sendo utilizado pelo usuário.

## 2. Behavioral Cloning

### 2.1. Algoritmo Behavioral Cloning

São três programas utilizados no processo. Drive.py: programa utilizado para a conexão com o Jaguar e é utilizado para testar os modelos criados. Model.py: programa onde é desenvolvido a criação da rede neural utilizada para a criação de modelos e o treinamento desses modelos para serem utilizados no Jaguar. Utils.py: onde está localizado as funcionalidades necessárias para o projeto, como processamento da imagem e criação de pacotes de dados para treinamento dos modelos.

Inicialmente foi necessário baixar a pasta "behavioral-cloning-one-camera", nessa pasta é possível ter acesso aos programas Drive.py, Model.py, Utils.py, as imagens que foram registradas pelas câmeras do Jaguar, as planilhas "driver_log.csv" e os modelos que serão criados. Cada uma das pastas são devidamente explicadas nos tópicos seguintes.

Para acessar a pasta "behavioral-cloning-one-camera" é necessário digitar no Terminal de comando: "cd" e arrastar a pasta para o Terminal, assim será entendido que se está acessando a pasta "behavioral-cloning-one-camera".

Obs.: Para executar os programas em python no Terminal, basta digitar, por exemplo: "python Model.py" ou "python Drive.py"

Durante a execução de alguns programas, foram requisitadas algumas bibliotecas, portanto foi necessário instalá-las para que o programa pudesse ser executado corretamente. As bibliotecas requisitadas foram: Pandas, Numpy, Sklern, Keras, Utils, argparse, os.

Obs.: Para instalar as bibliotecas solicitadas, basta digitar: ""

### 2.2. Ler via rede de dados a aceleração enviada a cada motor do Jaguar (Drive.py)

No arquivo Drive.py é possível realizar o controle do Jaguar para assim realizar o treinamento de movimentação do mesmo, onde ele vai captar as imagens que forem capturadas pelas câmeras e vai salvá-las na pasta "behavioral-cloning-one-camera/Data/IMG".

### 2.4. Ser capaz de visualizar e salvar uma certa quantidade de imagens por segundo, via python.

Para visualizar as imagens das câmeras do Jaguar é necessário executar o programa Model.py.

### 2.5. Criar interface de treinamento da rede neural, salvando dados dos encoders e câmeras

Inicialmente se executa o arquivo Model.py, o resultado dessa execução são arquivos ".h"(hierarchical data format) numerados referentes aos melhores modelos criados.

O diretório das imagens e os valores associados a elas, chamados de labels, são armazenados em um arquivo .csv, que
é um formato de arquivo de texto que pode ser usado para trocar dados de uma planilha entre aplicativos, e será utilizado na hora da criação dos modelos.

## 3. Adequar rede neural para correto funcionamento com o jaguar

### 3.1. Modelar e treinar Rede Neural com dados do Jaguar

Para isso foi necessário abrir o Terminal e iniciar o programa Drive.py, responsável pela movimentação do Jaguar.
Em seguida inicializou-se outro Terminal, sem fechar o anterior, nele foi executado o programa Model.py, para assim o modelo de rede neural ser criado.

### 3.2. Atuar no Jaguar através da rede neural

Para atuar no Jaguar foi necessário inicializar o ROS Kinetic


