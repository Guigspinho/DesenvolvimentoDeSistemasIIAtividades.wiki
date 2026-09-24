# TG3

### PDF contendo todos os itens pedidos no enunciado (Para melhor visualização)
[Especificacao_Suplementar_SistemaDescarte.pdf](https://github.com/user-attachments/files/32630154/Especificacao_Suplementar_SistemaDescarte.pdf)

<img width="624" height="203" alt="image" src="https://github.com/user-attachments/assets/c0baa373-d5c1-4983-9ef7-1a7f0610ddde" />

# Introdução
Este documento é o repositório de todos os requisitos do sistema de descarte de materiais recicláveis não documentados nos casos de uso. Também são apresentadas as regras de negócio que definem as condições para validação dos itens, obtenção e utilização dos pontos e acesso às recompensas disponíveis.

# Requisitos 

## Funcional
	RF01 – Inserir item reciclável
O usuário pode iniciar o processo de descarte. 

O usuário pode inserir o item reciclável no sistema.

O sistema deve identificar o item inserido.

O sistema deve verificar o material do item.

O sistema deve informar o resultado da identificação e validação.


	RF02 – Validar item reciclável
O sistema deve receber o item inserido pelo usuário.

O sistema deve verificar o tipo do item.

O sistema deve verificar o material do produto.

O sistema deve consultar os dados necessários para realizar a validação.

O sistema deve informar se o item é válido para descarte.

	RF03 – Concluir descarte
O usuário pode inserir os itens que deseja descartar.

O sistema deve validar os itens.

O usuário pode solicitar a conclusão do descarte.

O sistema deve registrar o descarte.

O sistema deve calcular a pontuação correspondente.

O sistema deve  confirmar a conclusão do descarte.

	RF04 – Imprimir lista de itens descartados
O usuário pode solicitar a impressão.

O sistema deve recuperar os itens descartados.

O sistema deve recuperar a quantidade de pontos obtida.

O sistema deve gerar a lista.

O sistema deve disponibilizar a impressão.

	RF05 – Visualizar pontos e recompensas
O usuário pode acessar a plataforma de pontos.

O sistema deve identificar a conta do usuário.

O sistema deve apresentar a quantidade de pontos.

O sistema deve apresentar as recompensas disponíveis.

	RF06 – Escolher recompensa
O usuário pode consultar as recompensas disponíveis.

O sistema deve apresentar as opções.

O usuário pode selecionar uma recompensa.

O sistema deve apresentar as informações da recompensa selecionada.

O usuário pode confirmar sua escolha.

	RF07 – Resgatar recompensa
O usuário pode selecionar uma recompensa.

O sistema deve verificar os pontos disponíveis.

O usuário pode confirmar o resgate.

O sistema deve realizar a troca dos pontos pela recompensa.

O sistema deve confirmar o resgate.

O sistema deve enviar/disponibilizar o código do Gift Card ao usuário.


## Segurança

### Autenticação do usuário
O usuário deve estar devidamente logado em sua conta para acessar a plataforma de pontos.

### Duplo fator de autenticação
O sistema deverá permitir a utilização de duplo fator de autenticação.

## Usabilidade

### Clareza da opção de coleta
A opção “Iniciar coleta” deverá ser apresentada de forma clara e de fácil entendimento no totem.

### Identificação dos materiais
O sistema deverá apresentar a lista de produtos descartados indicando o material de cada item, contribuindo para a conscientização do usuário.

### Alertas sonoros
O sistema deverá emitir alertas sonoros para informar se o produto foi inserido corretamente ou não.

## Confiabilidade

### Validação no banco de dados
O sistema deve validar os itens utilizando os dados armazenados no banco de dados.

### Validação do código de pontos
O sistema deve validar e confirmar o código antes de adicionar os pontos à conta do usuário.

## Desempenho
### Tempo de verificação do item
O sistema não deverá ultrapassar 1 segundo para verificar o tipo do item.

### Tempo de validação
O sistema não deverá ultrapassar 5 segundos para validar todos os itens.

### Tempo de impressão
O sistema não deverá ultrapassar 5 segundos para formatar a impressão dos pontos.

# Regras de Negócio
<img width="643" height="676" alt="image" src="https://github.com/user-attachments/assets/6e3f4dd3-5b0d-4a3d-8631-35e3f0881765" />
