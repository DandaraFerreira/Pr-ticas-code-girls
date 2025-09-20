# Pr-ticas-code-girls
Nuvem, AWS

#Livro indicado: Jeff Bezos e a era da Amazon.
Amazon Web Services(AWS): resposta à necessidade de oferecer serviços de arquitetura em nuvem.

IaaS -> Tudo que se constrói do zero, tudo que se migra, a rede te dá apenas a insfraestrutrua básica.
PaaS -> A nuvem fornece a estrutura + a plataforma pronta para o desenvolvimento, o usuário apenas precisa criar e gerenciar aplicativos sem se preocupar com o hardware ou o SI(Constrói).
ex: AWS Lambda.
SaaS -> A nuvem fornece software prontp para uso, então o usuário apenas utiliza o software, sem se preocupar com a infraestrutura, SI ou configuração(Apenas usa).
ex: Gmail, Zoom.

Regions -> Área geográfica global que agrupa vários datacenters chamados de Zonas de Disponibilidade.
Datacenters -> Instalação física que contém servidores e outros recursos de infraestrutura. 

Mapa das regions: <img width="792" height="412" alt="image" src="https://github.com/user-attachments/assets/34ec1789-ab9e-414b-a480-b75a0e9eae41" />

IAM - Ident Acess Memory
EC2-> Elastic Compute Cloud, máquina virtual na AWS composta por: CPU, memória, disco, rede e sistema operacional.
-Otimizar recurso é poupar custos.

EC2 vertical (scaling up): aumenta ou diminui recursos da mesma instância (mais CPU, RAM, armazenamento).
- Data Warehousing é uma aplicação/uso que pode rodar no EC2 ou se integrar a ela.
ex.: passar de t3.medium para t3.2xlarge.
EC2 horizontal (scaling out): adiciona mais instâncias iguais para distribuir a carga, sem mexer nos recursos de cada uma.
ex.: de 2 para 5 instâncias t3.medium.

EC2 (Elastic Compute Cloud) é o serviço de computação em nuvem da AWS.
Permite criar servidores virtuais (instâncias) com o sistema operacional que for escolhido (Linux, Windows, etc.).

Recursos:
  Elastic IPs → IP público fixo para a instância.
  EBS (Elastic Block Store) → disco persistente para EC2.
  Security Groups → firewall virtual por instância.
  Key Pairs → autenticação SSH para acesso seguro.


EBS -> Serviço AWS que fornece armazenamento em blocos para ser usad junto com instâncias EC2, funciona como se fosse HD/SSD da máquina virtual.
- Storage: definição de aramazenamento de dados.



