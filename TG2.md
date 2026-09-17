# Modelagem de negócio e prototipação

## Modelo de Domínio:

<img width="1824" height="542" alt="image" src="https://github.com/user-attachments/assets/b2a10dce-3e23-4ded-9d43-f88fd7b01476" />

### Descreva como a modelagem foi realizada. Por exemplo, quais partes foram definidas usando padrões de análise e quais modificações foram realizadas; quais partes foram descritas tendo como base os casos de uso, etc.;

Inicialmente buscamos comparar o nosso sistema, contexto e interações (a partir do diagrama de caso de uso) com 
os exemplos de padrões de análise observados em aula. Concluímos que o que mais se assemelhava ao nosso sistema era o de Reparo de um objeto, então trocamos algumas partes do contexto para observar e confirmar melhor essa escolha: Um cliente deseja reciclar um objeto em um ponto de coleta. Um ponto de coleta faz parte de uma rede de pontos de coleta. E assim em diante.
Por mais que muitos pontos fossem semelhantes ao nosso, ainda era necessário algumas modificações e ajustes, então começamos a modelar pelo cliente e seguimos o fluxo principal do descarte do reciclado (semelhante ao do padrão de análise) e em seguida modelamos os pontos adicionais do sistema, como o totem e o sistema de pontos que ele possui.

## Prototipação:

### Sistema de Pontos
Link para o Protótipo Interativo:
https://www.figma.com/proto/JfXyDyluWGQI8B2hbCteY2/Sem-t%C3%ADtulo?node-id=1-2&p=f&t=EWiAQQMCINhlVGDX-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A2

### Sistema de Coleta
Link para o Protótipo Interativo:
https://www.figma.com/proto/JkRqGomyayvykHBS1cDnUR/tela_coleta?node-id=1-4&p=f&t=eM1BHOFy5YEBNP7d-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A3

### Sistema de Pontos

#### Login
<img width="864" height="615" alt="image" src="https://github.com/user-attachments/assets/74b90bf5-34a4-468c-9f00-d909ccc9565e" />

Tela De Login do usuário, contendo o nome do sistema, campo para inserção de e-mail e senha, foto de perfil e botão para logar e entrar no site.

#### Página Inicial
<img width="918" height="652" alt="image" src="https://github.com/user-attachments/assets/c7ef7eb3-f6bc-48c0-8733-96c8da540b2e" />

A página inicial contém uma barra superior com a foto de perfil (que clicando leva ao perfil) os pontos do usuário (representado por um exemplo de 4.528) e botões para as páginas principais do site. Abaixo contém um tutorial de navegação e do lado sugestão de Gift Cards baseado nas preferências do usuário. Abaixo o histórico de resgates aparece em fileira.

#### Perfil
<img width="1041" height="741" alt="image" src="https://github.com/user-attachments/assets/c2781085-9df2-47aa-afc0-27fc76efbf91" />

No perfil temos a foto de perfil do usuário ampliada, ao lado dela o seu nome e uma descrição fornecida pelo mesmo. Abaixo há estatísticas gerais do usuário, como o total de pontos resgatados desde o seu cadastro, total de lixo reciclado, entre outros.

#### Sobre
<img width="955" height="680" alt="image" src="https://github.com/user-attachments/assets/da2ebd2f-cf16-40e7-98c5-5435b8b054d7" />

No Sobre, tem um painel curto contendo os benefícios de utilizar o programa de pontos/ponto de coleta (com ícones pequenos relacionados a cada frase), abaixo um texto sobre o programa e um passo a passo para auxiliar o usuário desde o descarte dos itens até o resgate de cartões presentes.

#### Gift Cards
<img width="865" height="614" alt="image" src="https://github.com/user-attachments/assets/5df74cb8-ef32-4322-b0f0-7c879593c951" />

Página contendo diversas fotos com os cartões presentes disponíveis para resgate, ao clicar em um deles, é direcionado para mais detalhes.

#### Gift Cards - Consultar Recompensa
<img width="993" height="708" alt="image" src="https://github.com/user-attachments/assets/3dfa8fac-d6ce-461f-937a-6c41b7ecade9" />

Página contendo a foto do cartão presente escolhido, com o seu valor em pontos e uma breve descrição do produto. Abaixo um botão para continuar o resgate, que direciona o usuário para a confirmação do resgate.

#### Gift Cards - Resgatar Recompensa
<img width="1033" height="735" alt="image" src="https://github.com/user-attachments/assets/c56b9e47-6f88-45f0-b257-24ab85b6d649" />

Confirmação do resgate com o valor em pontos e o endereço de e-mail que vai receber o código do cartão presente.

#### Gift Cards
<img width="1036" height="736" alt="image" src="https://github.com/user-attachments/assets/b848d079-4955-4770-b5c3-c26c3f95f73e" />

É informado que o resgate foi concluído e o valor do resgate.

#### Resgatar Código de Pontos
<img width="1034" height="736" alt="image" src="https://github.com/user-attachments/assets/c02c2a3b-7e50-42f4-8311-fe917a46d3a7" />

Página para o resgate do código que o totem do ponto de coleta imprime, com o espaço para a inserção do código e o botão para resgatar.

#### Resgatar Código de Pontos
<img width="917" height="652" alt="image" src="https://github.com/user-attachments/assets/eee7efc5-70ce-42f9-b684-344d54cdd5c0" />

Após a validação do código, é apresentada uma confirmação de que o código foi resgatado com sucesso e a quantidade de pontos que foi obtida

### SISTEMA DO TOTEM DE COLETA

#### Homepage
<img width="1195" height="835" alt="Captura de tela 2026-09-17 175715" src="https://github.com/user-attachments/assets/981105cc-8ff8-4215-af0d-b69715ad506f" />

Tela inicial de acesso ao processamento de produtos descartáveis

### Tela de processamento
<img width="1196" height="841" alt="Captura de tela 2026-09-17 180752" src="https://github.com/user-attachments/assets/7f5006c1-a2a5-4197-bab3-c19dc22ae7fc" />

Tela em que o usuário irá passar o código de barras dos produtos, um por vez, e o sistema irá registrando os nomes e tipos na tela até o usuário clicar em finalizar

#### Validação
<img width="1197" height="825" alt="Captura de tela 2026-09-17 180810" src="https://github.com/user-attachments/assets/96127b8a-b55c-4611-82df-e6720de55e0b" />

Tela em que o sistema consulta o banco de dados e valida cada um dos produtos registrados. Ao validar aparece o botão imprimir pontos

#### Impressão 

<img width="1193" height="837" alt="Captura de tela 2026-09-17 180824" src="https://github.com/user-attachments/assets/7ed74d02-cde2-4301-b9c8-ecac75c940b1" />

Tela em que finalizado o processo, aparece a quantidade de produtos confirmados e a quantidade de pontos ganhos.