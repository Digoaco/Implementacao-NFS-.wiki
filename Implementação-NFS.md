# Implementação NFS

Este é um exercício de avaliação da disciplina Sistemas Distribuídos, curso Ciência da Computação do Instituto Federal de Educação, Ciência e Tecnologia do Maranhão - Campus Imperatriz. 
Discentes: Diego Alves da Conceição Oliveira e Lúcio


# Estrutura da Implementação

1. Instalação (configuração[especificação] de máquina, sistema operacional e prints de instalação dos serviços explicando os passos).
2. Montar cliente NSF 
3. Montar servidor NSF 
4. Interligar uma partição entre cliente e servidor usando NFS
5. Copiar arquivos de 1MB, 10MB, 50MB, 100MB, 1GB, 5GB e 10GB e detalhar cada etapa (prints e informações de saída)
6. Documentar a etapa 5 usando CABO LAN (cat5 ou cat6) e WIFI para as cópias (especificar velocidade do cabo ou do WiFi para medição).

# 1. Instalação e configuração da máquina física e criação da máquina virtual

A máquina física utilizada para a instalação do servidor NFS foi:  
Processado: Rayzen 5 5600G  
Memória RAM: 32 Gb 3200Mhz  
Nvme: 1 tb Gen 3x4 
SO: Windows 11 
 
Utilizou-se nesse computador o VirtualBox para gerenciar a máquina virtual que recebeu a distribuição linux onde foi instalado o servidor NFS, a baixo tem-se a configuração da máquina:  
Armazenamento: 20 Gb  
Memória Principal: 8 Gb   
Sistema Operacional: Linux Mint  

Neste momento a instalção do VirtualBox será ignorado, porém toda a [Documentação](https://www.virtualbox.org/manual/UserManual.html) pode ser lida neste link.  

![virtualbox](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/4de88b8c-ef80-4ea5-bb7d-be61ef602a76)  

Na tela inicial do Virtual box clique no menu Máquina > Novo ou (Ctrl+N)   


![virtualbox02](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/46000e36-3331-418c-a39a-c2ea60bfa606)

Na janela que vai abrir é necessário informar o nome da máquina virtual, usou-se Mint, em Pasta deixou-se o padrão onde vai ser instalado a máquina mas você pode mudar caso queira, em Imagem ISO deixou-se em branco, em Tipo selecionou-se Linux e em Versão usou-se Other Linix (64-bit) pois o Mint não foi encontrado na lista, após isso clique em Próximo(N).  


![virtualbox04](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/a78f288c-f0f3-4cc2-b33b-c8fc7e8487b1)

Na janela seguinte definiu-se 8000 Mb (8 Gb) para Memória Base e apenas 1 CPU em Processadores.   
 

![virtualbox06](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/46dca0a8-a265-4908-b043-9f5d6badb07d)

Na próxima janela define-se o tamanho do disco rígido virtual que no caso foi 20 Gb.   

![virtualbox07](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/12b65025-b801-47b7-8850-415299382a9c)  

Agora é só conferir se está tudo ok na janela de Sumário da Máquina e clicar em Próximo.

![virtualbox08](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/107664e6-8f8b-405f-b0f9-ab698fc1baaf)

Nesse momento já temos a máquina virtual chamada Mint, e do lado é possível ver as informação de configuração da máquina, agora com a máquina selecionada é preciso clicar no botão Iniciar logo no topo da área central, assim vamos iniciar a máquina para fazer a instalação do Sistema Operacional. 

![virtualbox09](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/9e615bff-f8b0-4a6b-8068-8e708019638f)

Na tela que se abre é necessário selecionar o arquivo ISO do SO escolhe que neste caso foi o Mint e clicar em Montar e Tentar Novo Boot.  

![virtualbox10](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/96a676ef-2a36-4788-9846-135f7353e144)

Nesse momento é apresentado a tele de instalação do Mint, selecione OEM Install, o processo é muito simples tendo apenas que escolher o Idioma, Layout do Teclado, quando aparecer o alerta de que toda informação do disco será apagada nada de pânico é só clicar em próximo sem medo pois estamos trabalhando com um disco virtual, após isso basta informar o fuso horário, e os dados de acesso como nome do computador e senha, na [Documentação](https://linuxmint-installation-guide.readthedocs.io/pt-br/latest/install.html) oficial do Mint você pode ver todo o processo de forma detalhada.   

# 2. Instalação do NFS (Lado Servidor)
Agora vamos instalar o servidor NFS, para isso abrimos o terminal e inserimos o seguinte comando sudo apt-get install nfs-kernel-server e damos enter e quando perguntar se quer continuar apertamos "S" para sim. 

![NFS01](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/dcacaeb1-9c58-49ff-aab5-5f010dd28ab1)

Após a instalação é necessário fazer as configuração do NFS, para iniciar vamos criar a pasta intranet, ainda no terminal inserimos o comando  mkdir /intranet, agora temos que editar o arquivo exports com o nano. 

 
![NFS02](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/64eddef0-a8b1-4e00-88e1-d7f59274eb0a) 

Agora com o nano aberto vamos editar o arquivo inserindo o código /intranet
*(rw,sync,no_subtree_check,no_root_squash) no final do arquivo como na imagem abaixo, dessa forma a pasta intranet passa ter leitura e escrita, além de atualização automática.


![NFS03](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/4b057bb7-501f-4f13-ac1d-fbb00a7eb13b) 

Agora vamos configurar as permissões, para isso vamos editar o arquivo hosts.deny utilizando o nano, no terminal vamos inserir o comando #sudo nano /etc/hosts.deny, com o arquivo aberto vamos inserir as seguintes linhas:   
portmap: ALL   
lockd: ALL  
mountd: ALL  
rquotad: ALL   
Dessa forma estamos negando tudo, porém no arquivo seguinte vamos liberar, veja como ficou na imagem abaixo.


![NFS04](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/c66f104d-cf91-4147-a616-093d39fc89cc) 

Agora é necessário liberar o acesso a hosts específicos, o processo é bem semelhante ao passo anterior, porém dessa vez o arquivo a ser editado no nano será o hosts.allow, o comando seguinte deve ser inserido no terminal, #sudo nano /etc/hosts.allow, e quando o arquivo abrir deve ser inserido as seguintes linhas de texto:    
portmap: 10.0.0.0/24    
lockd: 10.0.0.0/24     
rquotad 10.0.0.0/24     
mountd: 10.0.0.0/24     
statd: 10.0.0.0/24      

Lembrando que o IP 10.0.0.0 deve ser trocado pelo IP utilizado na sua rede, veja na imagem abaixo como ficou o nosso arquivo. 

![NFS05](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/1f934408-316a-4eb3-a84c-10b4e8826705)

Agora é só reiniciar o serviço NFS, inserindo no terminal o seguinte comando #sudo /etc/init.d/nfs-kernel-server restart.


# 3. Instalação do NFS (Lado Cliente) 

A instalação do cliente não exigem tanta configuração tornando o processo mais tranquilo, para iniciar usa-se o comando #sudo apt-get install nfs-common novamente vai ser notificado o tamanho do arquivo e perguntar se pode prosseguir, da mesma forma que foi feito na instalação do servidor, veja imagem abaixo.   

![Instalação](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/7f3c9b81-049f-4369-93cb-915fca82ddd2) 


Agora será criado a pasta no cliente que vai ser sincronizada com o servidor, o comando para isso é #sudo mkdir /media/intranet neste caso o diretório /intranet do cliente está sendo criada dentro do diretório /media, veja imagem abaixo. 

![Criando diretório](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/b506c851-347c-4742-8f84-f66957ab9fac)


#  4. Interligar uma partição entre cliente e servidor usando NFS 
Com a pasta criada anteriormente agora vamos editar o arquivo de montagem das tabelas de partições do Linux fstab, para isso vamos usar o seguinte comando no terminal #sudo nano /etc/fstab quando abrir vamos inserir a seguinte linha de comando ip-servidor:/intranet /media/intranet nfs rw 0 0 dessa forma essa pasta fará parte da montagem do sistema como se fosse uma partição, por meio dessa linha adicionada eu informa a origem por meio do ip e a pasta do servidor, depois do espaço eu tenho o destino no cliente que é a /media/intranet, digo que é do tipo nfs de leitura e escrita, e por fim o ponto de montagem 0 0, veja como ficou na imagem abaixo.  


![Config](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/49ffd412-9a70-44c0-a691-54e2904b6231) 

E por fim é feito a montagem da partição por meio do comando #sudo mount ip-servidor:/intranet /media/intranet lembrando que ao ligar a máquina automaticamente esse ponto de montagem será iniciado.   

# 5. Copiar arquivos de 1MB, 10MB, 50MB, 100MB, 1GB, 5GB e 10GB  

Neste ponto iremos fazer cópia de arquivos de tamanhos diferentes e por meio de cabo Cat5e e Wi-fi na rede 5G para demonstrar o desempenho do método, veja abaixo. 

## Rede Wi-fi 5G 
> 1Mb 
 
![1Mb wi-fi](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/a9ec5a2c-37c9-445a-9fb8-50ec8aa01922)       



> 10Mb 

![10Mb wi-fi](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/9f79ff50-00e6-406a-9367-c5c5fd69c7a3)       



> 100Mb 

![100Mb wi-fi](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/291760d2-bed6-4bad-a24f-8368b2bfe05c)      
 


> 1Gb

![1Gb wi-fi](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/5828ec9a-bd1e-495c-b65f-7f5806746dc6)     



> 5Gb  

![5Gb wi-fi](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/2513d91e-1202-4881-8762-ebbe6df99464)



> 10Gb 

![10Gb wi-fi](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/a3c57631-1bc3-414e-ac15-6c8893011373)      


## Rede Cabeada Cat5e     

> 1Mb   

![1Mb cat5e](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/1c514bbd-a7e3-4593-a92d-493fe8f2b40a)     



> 10Mb    

![10Mb cat5e](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/10fb1253-3628-424b-85a9-a6860af8abe7)       




> 100Mb    
 
![100Mb cat5e](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/20b5dbbb-a4fc-495d-bb5d-5aa16632ef06)       




> 1Gb
   
![1Gb cat5e](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/20670026-cac3-42f3-9bf2-07b45b20a05c)         




> 5Gb  

![5Gb cat5e](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/9e75b611-d162-4417-95c1-127c70e9796c)       




> 10Gb 

![10Gb cat5e](https://github.com/Digoaco/Implementacao-NFS-/assets/13697028/156885a5-1055-423b-b5d7-79ad977557f0)       

> Tabela Comparativa   

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/DESIGNER/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/DESIGNER/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.79in .51in .79in .51in;
	mso-header-margin:.31in;
	mso-footer-margin:.31in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{mso-number-format:"hh\:mm\:ss";}
.xl66
	{font-weight:700;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Meio de   Transferência | Tamanho | Taxa de Transferência | Tempo
-- | -- | -- | --
Cat5e | 1M | 3,56MB/s | 00:00:00
Wi-fi | 1M | 1,06MB/s | 00:00:00
Cat5e | 10M | 20,52MB/s | 00:00:00
Wi-fi | 10M | 2,85MB/s | 00:00:03
Cat5e | 100M | 40,52MB/s | 00:00:02
Wi-fi | 100M | 4,60MB/s | 00:00:24
Cat5e | 1G | 56,66MB/s | 00:00:17
Wi-fi | 1G | 4,86MB/s | 00:03:28
Cat5e | 5G | 66,18MB/s | 00:01:12
Wi-fi | 5G | 3,69MB/s | 00:21:39
Cat5e | 10G | 69,95MB/s | 00:02:34
Wi-fi | 10G | 4,79MB/s | 00:37:38



</body>

</html>


