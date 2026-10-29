# TG4

## Diagrama de sequência de projeto

<img width="1309" height="523" alt="Diagrama de Sequência" src="https://github.com/user-attachments/assets/03d72f4e-616c-4081-84e0-8c94a8bd32af" />


## Padrões GRASP - Utilização

### 1. Controlador: ctlTotem
A telaTotem não contém lógica de negócio nem decide o próximo passo a ser seguido, portanto surge a necessidade da utilização de um controlador (um objeto que não faz parte da camada de visualização) para delegar tarefas para os demais objetos. 

### 2. Criador: ctlTotem cria Coleta
Como o controlador delega as tarefas, ele conduz o caso de uso e tem os dados necessários para inicializar a coleta, por conta disso, é o responsável por criar a instância.

### 3. Baixo Acoplamento: telaTotem
A tela só conversa com o controlador, não precisando ter conhecimento de Coleta e nem do validador. Logo, se uma dessas duas classes mudarem, a telaTotem não precisa ser alterada, facilitando a manutenção do projeto.

### 4. Fabricação Pura: validador
A lógica de validação dentro de Coleta ou de ctlTotem acumularia mais resopnsabilidades que não são própria delas, podendo diminuir a coesão ou aumentar o acoplamento. Como alternativa, criamos o validador para concentrar essa lógica que não caberia dentro das outras classes.

### 5. Coesão Alta
Todos os objetos tem um papel bem definido, telaTotem serve apenas para apresentar e capturar entradas; cltTotem só coordena/delega; Coleta representa os dados da coleta e validador apenas faz a validação das informações. Portanto eles são responsáveis apenas pelos seus trabalhos principais, tornando o código limpo, de fácil manutenção e reutilizável