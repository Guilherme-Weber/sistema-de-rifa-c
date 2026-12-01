# Requisitos, concorrência e regras de negócio

Este documento consolida os requisitos levantados no Projeto Integrador I (UNIFACEAR, 2020), tendo como fonte primária o documento acadêmico original em [documentacao-projeto-integrador.docx](documentacao-projeto-integrador.docx), e registra o grau de atendimento no código-fonte em [src/rifa.c](../src/rifa.c).

## Análise de concorrência

O estudo inicial comparou três plataformas de rifa digital atuantes no mercado brasileiro em 2020 para justificar a criação de uma ferramenta offline sem cobrança de comissão:

| Plataforma | Canal | Estrutura de cobrança registrada no estudo | Limitações apontadas |
| --- | --- | --- | --- |
| **Rifa Tech** (RT Soluções Digitais) | Web | 6,8% de processamento + tarifa escalonada (R$ 0,69 até R$ 10; R$ 0,99 de R$ 11 a R$ 20; R$ 1,39 de R$ 21 a R$ 30; R$ 2,25 de R$ 31 a R$ 50; R$ 3,99 de R$ 51 a R$ 100) + R$ 10,60 no saque | Apenas web, sem aplicativo portátil nem uso offline |
| **Rifa** (Rifa.Link) | Aplicativo móvel | 10% no boleto ou 12% no cartão + R$ 0,70 por transação (criador) + R$ 3,50 por transação (comprador) + R$ 5,00 por transferência | Taxas elevadas que inviabilizam rifas de baixo valor |
| **Rifa-me** | Aplicativo Android | 6,80% de processamento + tarifa de emissão escalonada (R$ 0,69 a R$ 3,99 até R$ 100; 6% acima de R$ 100) | Disponível apenas para Android |

## Requisitos funcionais

| ID | Descrição no documento original | Situação em `src/rifa.c` |
| --- | --- | --- |
| **RF 1** | Cadastro de cliente: ao entrar no sistema, todo cliente deve realizar um cadastro | Atendido em `TelaCadastro()` e `pessoas[posicaoAtual]`, seguido de login em `autenticarPessoa()` |
| **RF 2** | Possibilidade de reserva e compra de números da rifa | Atendido na cartela `telacomosnumeros()` pelas teclas `1` (reserva) e `2` (compra) |
| **RF 3** | Sorteio dos números que representam os vencedores | Atendido na opção **Sortear Vencedores** de `menu2Admin()` com `srand(time(NULL))` e `rand() % 108` |
| **RF 4** | Cadastro pelo administrador dos prêmios a serem sorteados | Atendido na opção **Cadastrar Prêmios** de `menu2Admin()` para cinco prêmios (`pre1`..`pre5`) |

## Requisitos não funcionais

| ID | Restrição definida no documento original | Situação em `src/rifa.c` |
| --- | --- | --- |
| **RNF 1** | Somente clientes podem criar uma conta | Atendido no fluxo ativo (o acesso de administrador não exige cadastro; `TelaCadastroADM()` não está ligada ao menu) |
| **RNF 2** | Somente uma conta por usuário | Parcial: o código não verifica duplicidade de e-mail em `pessoas[]` durante o cadastro |
| **RNF 3** | Todos os usuários devem reservar ou comprar ao menos um número | Não imposto por código: o usuário pode pressionar `0` na cartela sem marcar números |
| **RNF 4** | Só é permitida a reserva ou compra de números disponíveis | Atendido pela verificação de `matrizstats` e `matrizpessoal` antes de gravar `1` ou `2` |
| **RNF 5** | Limite de até cinco sorteios para cinco ganhadores | Atendido pelo vetor fixo `vetorb[5]` e laço `while (contsort < 5)` |

## Regras de negócio

1. **Pagamento em dinheiro:** por operar localmente sem gateway financeiro, o pagamento dos bilhetes é tratado fora do sistema, em dinheiro.
2. **Prazo para números reservados:** números reservados (estado `1`) precisam ser convertidos em comprados (estado `2`) antes do sorteio, pois o algoritmo de sorteio aceita exclusivamente posições com `matrizstats[li][co] == 2`.

## Ferramentas do projeto acadêmico

Além da linguagem C com compilador MinGW/Dev-C++, o processo de modelagem registrado em [documentacao-projeto-integrador.docx](documentacao-projeto-integrador.docx) utilizou VisualG (prototipação inicial de algoritmos), Project Canvas Online (PM Canvas), Microsoft Excel e Draw.io (diagrama de casos de uso).
