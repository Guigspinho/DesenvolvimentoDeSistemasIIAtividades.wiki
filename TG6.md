# TG6

<img width="1600" height="848" alt="image" src="https://github.com/user-attachments/assets/816ed5a8-2648-45ae-98da-513d325fea4f" />

No desenvolvimento do sistema, utilizamos uma arquitetura dividida em quatro camadas: Apresentação, Aplicação, Negócio e Persistência, com o objetivo de organizar melhor o sistema e separar suas responsabilidades.

Camada de Apresentação: Responsável pela interação com o usuário, utilizando as interfaces UITotem e UIPortal, que permitem acessar as funcionalidades do sistema.

Camada de Aplicação: Responsável por receber as solicitações das interfaces e coordenar as operações do sistema, utilizando o ctlTotem e o controladorRecompensas.

Camada de Negócio: Responsável pelas principais regras e funcionalidades do sistema, como gerenciamento de coleta, descarte, pontos, recompensas e produtos.

Camada de Persistência: Responsável por armazenar, consultar e gerenciar os dados do sistema, utilizando o GerenciadorPersistencia e o SGBD.

Escolhemos essa divisão para facilitar a organização, manutenção e evolução do sistema, além de favorecer a alta coesão e o baixo acoplamento, fazendo com que cada camada tenha uma responsabilidade bem definida.