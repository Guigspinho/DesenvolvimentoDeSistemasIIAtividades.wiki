# TG5

## Diagrama de componentes

<img width="648" height="702" alt="Diagrama sem nome drawio" src="https://github.com/user-attachments/assets/af2e754d-8459-488d-8901-8d2d50104e72" />


## Descrição
### 1. Totem → GerenciamentoDescarte (IRegistroDescarte)
O Totem é onde o cidadão deposita o material. Ele só captura a interação e envia o tipo de material para o GerenciamentoDescarte registrar o item no ponto de coleta. A regra de negócio fica fora do totem (SRP) e ele depende da interface, não da implementação (DIP).

### 2. GerenciamentoDescarte → GerenciamentoPontos (ICalculoPontos)
Cada item descartado gera pontos. O descarte informa o material e o GerenciamentoPontos aplica a regra de conversão e credita o saldo. Mudar a pontuação mexe só no GerenciamentoPontos (OCP), e cada um tem uma responsabilidade (SRP).

### 3. GerenciadorColeta → GerenciamentoDescarte (IPontoColeta)
O funcionário registra o evento de coleta (data, hora, status) sobre um ponto de coleta e os itens acumulados nele. Por isso o GerenciadorColeta consulta o descarte, e não o contrário: o descarte não precisa saber que existe um histórico de coletas (SRP e DIP).

### 4. GerenciadorRecompensas → GerenciamentoPontos (IContaPontos)
Trocar pontos por recompensa exige verificar o saldo e debitá-lo. O GerenciadorRecompensas faz isso pela interface, sem mexer diretamente nos dados de pontos (DIP).

### 5. GerenciamentoDescarte → GerenciadorProdutos (ICatalogoMateriais)
O GerenciamentoDescarte está conectado ao GerenciadorProdutos porque, ao registrar um item reciclável, precisa verificar se o tipo de material é aceito e qual sua pontuação base. Essas informações pertencem ao catálogo de materiais mantido pelo GerenciadorProdutos, e o descarte as obtém pela interface ICatalogoMateriais. Essa separação evita duplicar a lista de materiais (SRP), permite incluir novos materiais sem alterar o descarte (OCP) e faz com que o descarte dependa de uma abstração e não de uma implementação concreta (ISP).

### 5. GerenciadorColeta, GerenciadorRecompensas e GerenciadorProdutos → GerenciadorPersistencia (IPersistencia)
Todos esses componentes guardam dados. Em vez de cada um falar com o banco, todos passam pelo GerenciadorPersistencia, que concentra o acesso. As regras de negócio não ficam misturadas com consultas e comandos de banco (SRP), e dependem de uma interface genérica de persistência (DIP). O Totem fica de fora porque só delega.

### 6. GerenciadorPersistencia → SGBD (IBancoDeDados)
O GerenciadorPersistencia traduz as operações de negócio em operações do banco. O SGBD é o armazenamento em si. Com essa separação, trocar de banco (por exemplo, MySQL por PostgreSQL) mexe só no GerenciadorPersistencia e o resto do sistema não percebe (OCP e DIP).
