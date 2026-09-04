# Cenário de Negócio/Concepção

## O problema ou oportunidade percebida:
O problema observado foi em tese a questão do descarte errôneo de objetos recicláveis em locais inapropriados.

## A razão ou justificativa para esta demanda:
A demanda surge porque muitas pessoas querem reciclar, mas não sabem onde ficam os pontos de coleta. A falta dessas informações dificulta o descarte correto, reduz a participação da população e faz com que materiais recicláveis sejam enviados ao lixo comum. Portanto, vimos que era necessário desenvolver um sistema que centralize e facilite o acesso a essas informações, incentivando a reciclagem e contribuindo para a preservação ambiental da cidade.

## A descrição sucinta do produto de software que será produzido:
O nosso produto de software tem como objetivo resolver essa problemática em torno da má gestão e controle da coleta de recicláveis. Teremos pontos de coleta espalhados pela cidade de São Paulo, neles haverá um sistema de validação e contagem de pontos onde o cliente irá passar o código de barra de cada produto e colocar acima da balança (semelhante ao autoatendimento em mercados), e a partir disso, confirmar e realizar o descarte, recebendo em troca um código impresso com o seu saldo de pontos. Esse código é utilizado e validado em um sistema online (site ou aplicativo, onde o cliente já vai estar devidamente cadastrado e logado) e receberá pontos virtuais para trocar por vale-presentes, descontos e outros produtos em lojas parceiras. 

## Identifique os clientes, usuários e demais envolvidos/impactados com o produto:
Cidadãos comuns de São Paulo, funcionário responsável pelos pontos de coleta, sistema do ponto de coleta, sistema de ganho de pontos.

## Identifique os principais critérios de qualidade para o produto:
-  Mapa para localizar o ponto de coleta mais próximo do usuário, retornando de forma rápida e precisa a distância e localização dos pontos próximos.
- Realizar a validação de cada produto a partir do seu código de barra e peso de forma precisa

# Modelo de caso de uso

## Identificar casos de uso de negócio por ator (cumprir metas do usuário):
Cidadão comum SP: Inserir produto reciclável; Concluir descarte; Utilizar o código de pontos.

Funcionário Responsável pelo ponto de coleta: Buscar coleta; Confirmar coleta.

Sistema do ponto de coleta: Validar coleta; Imprimir código de pontos.

Sistema de ganho de pontos: Adicionar pontos na conta; Resgatar recompensa.

## Descrever os casos de uso de forma resumida:

### Cidadão Comum SP
**Inserir produto reciclável:** Um cidadão chega em um ponto de coleta com itens recicláveis para descarte. O sistema de ponto de coleta inicia. O cidadão insere os produtos no totem.

**Concluir descarte:** Um cidadão insere os produtos no totem. O sistema do ponto de coleta registra e valida cada item inserido. O cidadão confirma a inserção de todos os itens. O sistema de ponto de coleta valida o descarte. O cidadão clica em concluir o descarte.

**Utilizar o código de pontos:** O cidadão entra no site ou aplicativo e insere os seus dados para cadastro/login. O sistema de ganho de pontos valida os dados. O cidadão resgata o código disponibilizado pelo totem do ponto de coleta. O sistema de ganho de pontos valida o código e retorna os pontos para a conta do usuário.

### Sistema do ponto de coleta 

**Validar coleta:** Um cidadão passa todos os itens no totem. O sistema retorna a validação do processo, a opção de imprimir código de pontos

**Imprimir código de pontos:** O cidadão clica na opção imprimir código de pontos. O sistema retorna a impressão da nota fiscal contendo os pontos ganhos pelos itens depositados.

### Funcionário responsável pelo ponto de coleta

**Buscar coleta:** O funcionário responsável pelo ponto de coleta verifica os registros de descarte realizados nos totens. Totens respondem mostrando os registros

**Confirmar coleta:** Funcionário pega os itens. O funcionário confirma no sistema que os materiais registrados nos pontos de coletas foram recolhidos

### Sistema de ganho de pontos
**Verifica os materiais:** O sistema confere o tipo e a quantidade de materiais entregues.

**Registra a entrega:** O sistema informa os materiais recebidos e identifica a conta do cidadão.

**Adiciona os pontos:** Sistema calcula a pontuação conforme o tipo e a quantidade de materiais recicláveis entregues e adiciona a pontuação no saldo do cidadão

**Confirma o ganho:** O sistema informa ao cidadão que os pontos foram recebidos e permite que ele consulte seu saldo para usar em futuros benefícios.

### Sistema de resgate de recompensas
**Consultar recompensas:** O cidadão acessa o aplicativo e visualiza opções como descontos em mercados, cupons em restaurantes, vale-presentes, brindes e produtos de lojas parceiras.

**Resgatar recompensa:** O cidadão escolhe uma recompensa. O sistema verifica se há pontos suficientes, desconta os pontos e gera um cupom ou código.

**Utilizar recompensa:** O cidadão apresenta o código na loja parceira, que valida o cupom e aplica o desconto ou entrega o benefício.


# Especificação de Caso de Uso

| Campo | Descrição |
| --- | --- |
| **Identificador** | Cidadão comum SP |
| **Nome** | Concluir descarte |
| **Atores** | Principal: cidadão |
| **Sumário** | Após inserir os produtos, cada produto é registrado e validado no totem. Com isso, o cidadão confirma a inserção e a coleta é validada, concluindo o descarte. |
| **Pré-condição** | Ter realizado o descarte correto dos itens reciclados e o sistema ter verificado os produtos. |
| **Pós-condição** | O sistema validou os itens e o cidadão confirmou o descarte. |
| **Pontos de inclusão** | Verifica Materiais |
| **Pontos de extensão** | Imprimir código de pontos |

## Fluxo principal

| Ações do ator | Ações do sistema |
| --- | --- |
| 1. O cidadão insere os produtos no totem. | |
| | 2. O sistema registra e valida cada item inserido. |
| 3. O cidadão confirma a inserção dos itens. | |
| | 4. O sistema coleta e valida o descarte. |
| 5. O cidadão conclui o descarte. | |

## Fluxo alternativo: 5a. Cidadão insere produto no lugar errado

| Ações do ator | Ações do sistema |
| --- | --- |
| 1. O cidadão descarta o produto no local errado. | |
| | 2. O sistema registra, mas não valida o produto, pois ele está no local errado. |
| | 3. O sistema ejeta o produto para o descarte correto. |
| 4. O cidadão descarta o produto corretamente. | |

## Fluxo de exceção: 4a. O totem não consegue identificar o produto

Exemplo: falha na leitura do código de barras.

| Ações do ator | Ações do sistema |
| --- | --- |
| | 1. O sistema informa que não consegue identificar o produto e pede para o cidadão passá-lo novamente. |
| 2. O cidadão passa o produto novamente. | |
| | 3. O sistema registra o produto após uma nova leitura. |
| 4. O cidadão confirma a inserção.



<img width="1193" height="692" alt="SISTEMA_DE_COLETA" src="https://github.com/user-attachments/assets/d9c38089-8b01-4bab-86d0-a04fb5428d43" />

