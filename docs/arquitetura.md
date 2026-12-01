# Arquitetura e análise técnica

O Sistema de Rifa em C é um executável monolítico de console para Windows implementado em [src/rifa.c](../src/rifa.c) (1.461 linhas). O programa organiza toda a lógica de navegação, autenticação, controle da cartela e sorteio em um conjunto de funções auxiliares de tela e uma função `main()` baseada em laços `do-while` aninhados.

## Fluxo de navegação

```mermaid
flowchart TD
    Start["main()\nInicializa matrizes 6x18 e vetores"] --> M1["primeiroMenu()\nTelaInicio()"]
    M1 -->|"Linha 13: Administrador"| M2["menu2Admin()\nTelaADM1()"]
    M1 -->|"Linha 14: Usuário"| M3["TelaLoginCadastro()"]

    M2 -->|"Linha 13"| Premios["Cadastro de 5 prêmios\n(pre1..pre5)"]
    M2 -->|"Linha 14"| Sorteio["Sorteio de 5 números\n(rand() % 108, estado == 2)"]
    M2 -->|"Linha 15: Sair"| M1
    Premios --> M1
    Sorteio --> M1

    M3 -->|"Linha 13: Login"| Login["TelaLogin()\nautenticarPessoa()"]
    M3 -->|"Linha 14: Cadastro"| Cad["TelaCadastro()\npessoas[posicaoAtual]"]
    M3 -->|"Linha 15: Exit"| M1
    Cad --> M3
    Login -->|"Falha"| M3
    Login -->|"Sucesso"| Cartela["telacomosnumeros()\nGrade 6x18 (001..108)"]

    Cartela -->|"Tecla 1"| Res["Reserva na matrizpessoal\n(estado 1)"]
    Cartela -->|"Tecla 2"| Comp["Compra na matrizpessoal\n(estado 2) + vetorDP"]
    Res --> Cartela
    Comp --> Cartela
    Cartela -->|"Tecla 0"| Sync["Copia matrizpessoal para matrizstats"]
    Sync --> M1
```

## Renderização no console Windows

A interface textual usa telas de largura fixa (78 colunas molduradas com `*`) e posicionamento direto de cursor no buffer do console:

- `gotoxy(int x, int y)` encapsula `SetConsoleCursorPosition(GetStdHandle(STD_OUTPUT_HANDLE), p)` de `windows.h`.
- `getch()` (de `conio.h`) lê teclas sem eco; setas são tratadas pelos códigos de scan `ACIMA` (`72`), `ABAIXO` (`80`), `ESQUERDA` (`75`) e `DIREITA` (`77`), e a confirmação usa `13` (`Enter`).
- `system("color f0")` define fundo branco e texto preto no início de `main()`, e `system("cls")` limpa o console a cada transição de tela ou movimento de seta.
- `setlocale(LC_ALL, "portuguese")` configura a acentuação conforme a codificação Windows-1252 (ANSI) do arquivo-fonte.

### Mapa de funções em `src/rifa.c`

| Função | Responsabilidade | Estado |
| --- | --- | --- |
| `gotoxy(x, y)` | Move o cursor do console para `(x, y)` via Win32 | Ativa |
| `autenticarPessoa(email, senha)` | Percorre `pessoas[0..TAM-1]`, valida credenciais com `strcmp` e preenche `pessoaLogada` | Ativa |
| `TelaInicio()`, `TelaADM1()`, `TelaLoginCadastro()`, `TelaLogin()`, `TelaCadastro()`, `Telavasia()`, `telacomosnumeros()` | Desenham as molduras e textos das telas no console | Ativas |
| `primeiroMenu()`, `menu2Admin()` | Controlam o marcador `@` na coluna 29 e retornam a linha escolhida | Ativas |
| `TelaCadastroADM()`, `errocadastro()`, `telaCadastroPremios(...)` | Protótipos mantidos no código-fonte, sem chamada no fluxo principal | Inativas |

## Estruturas de dados em memória

Todas as estruturas têm tamanho fixo definido pela constante `#define TAM 108` (mesmo número de casas da cartela `6 x 18`):

| Símbolo | Escopo | Tipo / Dimensão | Função |
| --- | --- | --- | --- |
| `pessoas` | Global | `struct gente[108]` | Armazena e-mail, nome, senha, índice `pessoaAtual` e `matrizpessoal[6][18]` de cada comprador |
| `pessoaLogada` | Global | `struct gente` | Cópia dos dados do usuário autenticado na sessão atual |
| `posicaoAtual` | Global | `int` | Contador de compradores cadastrados e próximo índice livre em `pessoas` |
| `matriztests` | Local (`main`) | `int[6][18]` | Mapa constante com os números sequenciais de `1` a `108` |
| `matrizstats` | Local (`main`) | `int[6][18]` | Estado global de cada número: `0` livre, `1` reservado, `2` comprado |
| `vetorDP` | Local (`main`) | `int[108]` | Associa cada índice de número comprado (`num - 1`) ao identificador do comprador |
| `vetorb` | Local (`main`) | `int[5]` | Armazena os cinco números sorteados para evitar repetições |
| `pre1`..`pre5` | Local (`main`) | `char[100]` | Descrições dos cinco prêmios cadastrados pelo administrador (`cadpremio = 1`) |

### Estados da cartela

```text
0 (livre) ── tecla 1 ──► 1 (reservado) ── tecla 2 ──► 2 (comprado)
   │                                                      ▲
   └────────────────────── tecla 2 ───────────────────────┘
```

As marcações feitas durante a sessão do comprador são gravadas primeiro em `pessoas[pessoaLogada.pessoaAtual].matrizpessoal` e sincronizadas com `matrizstats` quando o usuário pressiona `0` para sair da cartela.

## Pontos de atenção da implementação

Por se tratar de um projeto acadêmico preservado fielmente em relação à entrega original de 2020, o código possui comportamentos documentados abaixo para referência de leitura ou manutenção futura:

- **Condição de parada do sorteio:** o laço `while (contsort < 5)` só avança quando sorteia um número distinto com `matrizstats[li][co] == 2`. Se houver menos de cinco números comprados, o programa entra em laço infinito.
- **Faixa do sorteio (`rand() % 108`):** gera inteiros de `0` a `107`. Como `matriztests` contém valores de `1` a `108`, o número `108` nunca é selecionado e o valor `0` não encontra correspondência na matriz, reaproveitando `numer1`/`numer2` da iteração anterior.
- **Identificação do vencedor em `vetorDP`:** ao comprar um número, `main()` atribui `vetorDP[num - 1] = posicaoAtual` (total de usuários cadastrados até o momento) em vez de `pessoaLogada.pessoaAtual + 1`. Quando o primeiro comprador faz uma compra depois de outros usuários já terem se cadastrado, o sorteio exibe o último usuário cadastrado como vencedor.
- **Navegação vertical na cartela (`ACIMA`):** na linha 1297 de `src/rifa.c`, a guarda `if (contlinha > 0) contlinha = 0;` zera o índice lógico da linha ao pressionar a seta para cima, desalinhando `contlinha` da linha visual `linha` quando o cursor desce além da segunda fileira e sobe novamente.
- **Entradas sem limite de buffer:** o código utiliza `gets()` e `fflush(stdin)` em buffers de `char[100]`, prática comum no Dev-C++ em C89 e motivo da flag `-std=gnu89` na compilação com GCC atual.
- **Estruturas não utilizadas:** `struct Pessoa ADM[TAM]`, `TelaCadastroADM()`, `struct dadosdecadastro`, `struct NDP`, `temp[108]` e a validação de caracteres comentada no cadastro permanecem no arquivo como registros da evolução do projeto.
