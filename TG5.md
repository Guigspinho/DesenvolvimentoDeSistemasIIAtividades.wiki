# TG5

## Diagrama de componentes

<img width="648" height="702" alt="Diagrama sem nome drawio" src="https://github.com/user-attachments/assets/af2e754d-8459-488d-8901-8d2d50104e72" />


## Descrição
### 1. Totem → GerenciamentoDescarte (IRegistroDescarte)
O Totem é onde o cidadão deposita o material. Ele só captura a interação e envia o tipo de material para o GerenciamentoDescarte registrar o item no ponto de coleta. A regra de negócio fica fora do totem (S) e ele depende da interface, não da implementação (D).

### 2. GerenciamentoDescarte → GerenciamentoPontos (ICalculoPontos)
Cada item descartado gera pontos. O descarte informa o material e o GerenciamentoPontos aplica a regra de conversão e credita o saldo. Mudar a pontuação mexe só no GerenciamentoPontos (O), e cada um tem uma responsabilidade (S).

### 3. GerenciadorColeta → GerenciamentoDescarte (IPontoColeta)
O funcionário registra o evento de coleta (data, hora, status) sobre um ponto de coleta e os itens acumulados nele. Por isso o GerenciadorColeta consulta o descarte, e não o contrário: o descarte não precisa saber que existe um histórico de coletas (S e D).

### 4. GerenciadorRecompensas → GerenciamentoPontos (IContaPontos)
Trocar pontos por recompensa exige verificar o saldo e debitá-lo. O GerenciadorRecompensas faz isso pela interface, sem mexer diretamente nos dados de pontos (D).

### 5. GerenciadorRecompensas → GerenciadorProdutos (ICatalogoProdutos)
Uma recompensa só existe se há um produto ou vale para resgatar. O GerenciadorProdutos mantém esse catálogo (loja parceira, valor, disponibilidade) e o GerenciadorRecompensas o consulta. Assim, adicionar ou alterar produtos não exige mexer na regra de resgate (S e O).

### 6. GerenciamentoPontos, GerenciamentoDescarte, GerenciadorColeta, GerenciadorRecompensas e GerenciadorProdutos → GerenciadorPersistencia (IPersistencia)
Todos esses componentes guardam dados. Em vez de cada um falar com o banco, todos passam pelo GerenciadorPersistencia, que concentra o acesso. As regras de negócio não ficam misturadas com consultas e comandos de banco (S), e dependem de uma interface genérica de persistência (D). O Totem fica de fora porque só delega.

### 7. GerenciadorPersistencia → SGBD (IBancoDeDados)
O GerenciadorPersistencia traduz as operações de negócio em operações do banco. O SGBD é o armazenamento em si. Com essa separação, trocar de banco (por exemplo, MySQL por PostgreSQL) mexe só no GerenciadorPersistencia e o resto do sistema não percebe (O e D).
