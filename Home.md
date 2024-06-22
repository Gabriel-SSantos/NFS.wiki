## Introdução 

Este é um trabalho da disciplina de Sistemas Distribuídos, ministrada pelo professor [Paulo Henrique S. Barbosa](https://github.com/agenteph). O objetivo do trabalho em questão é criação de uma pasta compartilhada usando o protocolo NFS. 

O lado servidor foi feito no sistema linux pop_os. 

Aluno: Gabriel da Silva Santos
Disciplina: Sistemas Distribuídos
Instituição: Instituto Federal de Educação, Ciência e Tecnologia do Maranhão 


## Máquina virtual  
Será usada a Virtual Box-7.0.16 

### Criação da máquina virtual 
Começamos nomeando e selecionando a ISO
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/3521e2c5-1504-47eb-9d14-25de7fd9268d)

Especificando a memória e os processadores (não que a atividade irá exigir tudo)
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/ada0da29-839a-4f11-a7e9-3f1d7bbf6f31)

Definir o espaço de armazenamento, como testaremos a transferência de alguns arquivos grandes, vou escolher um bom tamanho de armazenamento
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/e6072c7c-c0df-4db3-9dfc-d07adf1f6921)
 
Um resumo
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/68bb3a04-cd56-48ad-9522-328aa6c90dd7)

Após isso ele vai iniciar, caso não, você poderá encontrar no virtual box, dê dois cliques que ele inicia 
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/9f8d24e1-0cf5-4b69-9099-f12a474c2837)

Nas telas de instalação

Configuramos a linguagem
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/82fde8ff-957e-45ee-a3b9-047afde63dcd)
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/b08cd266-3e30-4fb5-be83-2991a86b686d)

Configuramos o teclado 
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/18b2a093-5b91-4399-a590-4eaa564b18e3)

No tipo de instalação, marcaremos essa primeira opção 
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/b5baaf6e-7ee6-48ac-9188-b332cfe232e1)

Em armazenamento temos somente um espaço de disco, vamos só continuar
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/524f76e4-7a84-44d4-94b6-45f5973ae7dc)

Podemos só continuar 

Configurar o user
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/35e2ea32-9b3d-452e-a6b1-9550b24e616f)

Na tela seguinte, a senha

Vamos deixar sem encriptar
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/1d41a81e-7b33-4524-8d61-b6ef87e8a588)

Após isso ele começa a instalação. 

#### Preparação 
Abra o terminal e atualize os pacotes 
Comando: #sudo apt-get update
Comando: #sudo apt-get upgrade

Vamos baixar o net-tools
Coamndo: #sudo apt install net-tools

Ele vai nos dar o ifconfig, que nos permitirá checar a rede

### NFS
## Introdução 

O NFS é um protocolo baseado em RPC, com um relacionamento cliente/servidor entre a máquina que possui um sistema de arquivo a ser distribuído e a máquina que aguarda o acesso a estes sistemas de arquivos.

## Servidor
### Instalação
Comando: sudo apt-get install nfs-kernel-server

![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/b9ac7d11-4bc7-4917-96bf-309f3cc41e14)

### Configuração 
Vamos criar uma pasta para compartilhar, crie onde desejar, só procure saber o caminho

Entre no modo root
Comando: #sudo su

Agora, criamos a pasta
Comando: #mkdir compartilhada

A pasta pode ter qualquer nome, escolherei "compartilhada"

![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/c34fd92e-89dd-4db6-90dc-0378287196fa)

Criei a pasta dentro do meu user 

Vamos dar permissão total a ela 
Comando: #chmod 777 compartilhada/
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/7c83b587-eb3e-4fb4-9f67-f1f73f1e6661)


Agora vamos configurar alguns arquivos

O primeiro é exports
Comando: #nano /etc/exports
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/98fd52fc-43bd-42a9-8174-e7a11110115d)


Vamos inserir o caminho da nossa pasta e dar permissões para ela 
Escrever a linha: /home/gabriel/compartilhada *(rw,sync,no_subtree_check,no_root_squash)

![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/d4be89bb-6c77-4124-b316-02915d78cdae)

Assim a pasta terá leitura e escrita a atualização automática.

O próximo arquivo é o hosts.deny
Vamos negar algumas coisas da rede
Comando: # nano /etc/hosts.deny
Vamos inserir:

portmap: ALL
lockd: ALL
mountd: ALL
rquotad: ALL

![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/aa15b16c-4be7-44eb-970e-0cc1f5fbc558)

Agora vamos liberar o acesso para hosts específicos, no arquivo hosts.allow

Mas antes, vamos ver qual o nosso host, damos ifconfig
Comando: #ifconfig

![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/683e88ae-fd8f-43d2-8418-a1a4d8b57c2a)

Nosso ip é 192.168.2.138

Nosso host será, portanto, 192.168.2.0/24

Vamos abrir o arquivo
Comando: # nano /etc/hosts.allow

Inserimos: 

portmap: 192.168.2.0/24
lockd: 192.168.2.0/24
rquotad 192.168.2.0/24
mountd: 192.168.2.0/24
statd: 192.168.2.0/24

![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/8cdfed34-9c3f-435f-8b0c-1d2f325dd095)

Vamos reiniciar o serviço e ver o status 
Comando: # /etc/init.d/nfs-kernel-server restart

![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/fcff2771-fb67-4d87-8bb8-27610c9f09ee)

Não mostra nenhum erro parece tudo ok

## Cliente

O lado cliente não exige tanta configuração, a máquina usada será com o sistema ubunto linux 24.04, não detalharei muito. 

**O teste simples do NFS é feito com máquinas que estejam na mesma rede**

### Instalação 
Baixaremos o pacote nfs-common 
Comando: # sudo apt-get install nfs-common

### Configuração 
Vamos entrar em sudo também

Vamos também criar uma pasta para ser compartilhada, com o mesmo nome da pasta do lado servidor 
Comando: #mkdir compartilhada

Vamos dar a ela permissão total 
Comando: #chmod 777 compartilhada/

![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/e4f958b2-f34b-4e3c-ba72-29907c36a3cc)

Agora vamos fazer a montagem 

Vamos fazer uma montagem temporária com o comando mount, depois colocamos editamos o arquivo

O comando tem essa estrutura <ip-servidor>:/<caminho da pasta no lado servidor> /<caminho da pasta no lado cliente>

Comando: mount 192.168.2.138:/home/gabriel/compartilhada /home/gabriel/compartilhada

O caminho é o mesmo porquê as máquinas foram nomeadas da mesma forma. 
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/20581827-474c-4ba9-8543-27386f47ee7b)

Vamos testar. 

Entraremos na pasta compartilhada das duas 
https://github.com/Gabriel-SSantos/NFS/assets/97918580/18f6ac56-b499-4aad-9fad-6ba8a9a9044a

Funciona, vamos agora adicionar essa configuração no arquivo, lembrando que essa configuração somente fará a montagem sempre que o sistema for inicializado, tornando padrão 

Comando: #nano /etc/fstab

Adicionamos a linha 192.168.2.138:/home/gabriel/compartilhada /home/gabriel/compartilhada nfs rw 0 0

**Cuidado alterar errado esse arquivo pode danificar seu S.O.**

![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/3dd727ef-0b21-428a-a0d9-46c42a7bd373)

## Testes 
Vamos testar a velocidade 

Usaremos o comando #time rsync -avh --info=progress2 --stats pastaorigem pastadestino para medir a velocidade 

Lembrando que a estamos conectados na mesma LAN, com a máquina virtual em modo bridge

### 1MB 
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/ac2b9c71-3b3f-48ae-b622-a75678e592ed)

![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/81c692f1-da86-4318-be9e-5af4283d9815)

### 10MB
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/5df4cc70-45e0-427d-b22c-1e6a2984600c)

![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/74ce7be7-377a-424b-9c35-b1ba7141999f)

### 50M 
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/c9a13606-9d1e-48a4-bbba-c1940be88b4c)

![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/af1494be-f94e-4fdf-aae0-490221d2e632)

### 100 MB
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/df8d7bfe-d3b0-40d8-94e2-16807bf30da0)

![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/e3929db9-b50e-46af-84a4-f04517df667d)

### 1GB
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/ead479ff-fa18-4e97-ab67-2fc9381d1d15)

![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/ad153d29-1ea5-401b-8a57-5f95771c7c5e)

### 5GB 
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/ff47d799-5a7d-4ecb-9c66-3625fa642b70)

![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/2d77f0af-2e62-4ab1-84cf-670020363de9)

### 10GB
![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/3c6270dc-39bd-4037-9dbb-96934ed7619e)

![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/a438ef25-7a30-4fc0-afe8-568b0984994e)

![image](https://github.com/Gabriel-SSantos/NFS/assets/97918580/ef7b1db3-c035-472c-bdc3-753e23569220)

