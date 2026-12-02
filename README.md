<div align="center">
  <h1>Sistema de Rifa em C</h1>
  <p><strong>Sistema de rifa em terminal para Windows com cartela de 108 números, perfis de administrador e comprador e sorteio de até cinco prêmios.</strong></p>

  <p>
    <a href="https://github.com/Guilherme-Weber/sistema-de-rifa-c/releases/latest"><img src="https://img.shields.io/github/v/release/Guilherme-Weber/sistema-de-rifa-c?style=flat-square&label=vers%C3%A3o" alt="Última versão" /></a>
    <img src="https://img.shields.io/badge/linguagem-C%20(gnu89)-555555?style=flat-square" alt="Linguagem C (gnu89)" />
    <img src="https://img.shields.io/badge/plataforma-Windows%20Console-0078D4?style=flat-square" alt="Windows Console" />
    <img src="https://img.shields.io/badge/UNIFACEAR-Projeto%20Integrador%20I%20(2020)-2E7D32?style=flat-square" alt="UNIFACEAR Projeto Integrador I 2020" />
  </p>
</div>

Desenvolvido como trabalho acadêmico para o Projeto Integrador I do Centro Universitário UNIFACEAR (2020), o sistema oferece uma alternativa local e sem taxas de intermediação para rifas de baixo valor. Todo o programa está contido em [src/rifa.c](src/rifa.c) (1.461 linhas), compilado em um executável nativo de 30,5 KiB (`bin/rifa.exe`) com interface de console controlada pelas setas do teclado.

<p align="center">
  <img src="docs/images/tela-inicial.png" alt="Tela inicial do Sistema de Rifa em C exibindo seleção entre Administrador e Usuário" width="88%" />
</p>

<details>
<summary><strong>Mais capturas de tela: cartela de 108 números, menu do administrador e menu do usuário</strong></summary>

<p><strong>Cartela de 108 números (<code>telacomosnumeros</code>):</strong> grade 6 x 18 com navegação pelas setas e comandos de reserva (<code>1</code>), compra (<code>2</code>) e saída (<code>0</code>).</p>
<p><img src="docs/images/cartela-108-numeros.png" alt="Cartela de 108 números do Sistema de Rifa em C" width="88%" /></p>

<p><strong>Menu do administrador (<code>TelaADM1</code>):</strong> cadastro dos cinco prêmios e execução do sorteio dos vencedores.</p>
<p><img src="docs/images/menu-administrador.png" alt="Menu do administrador do Sistema de Rifa em C" width="88%" /></p>

<p><strong>Menu do usuário (<code>TelaLoginCadastro</code>):</strong> acesso a login e cadastro de compradores.</p>
<p><img src="docs/images/menu-usuario.png" alt="Menu do usuário do Sistema de Rifa em C" width="88%" /></p>

</details>

> [!NOTE]
> Todos os registros de usuários, prêmios e números da cartela residem apenas em memória RAM e são descartados ao encerrar o processo.

## Contexto e motivação

Plataformas comerciais de rifa online cobram taxas percentuais e tarifas fixas que inviabilizam campanhas de valor baixo. Na análise de concorrência do projeto original ([docs/requisitos.md](docs/requisitos.md)), os serviços avaliados aplicavam comissões de 6,8% a 12% sobre cada bilhete, além de tarifas por transação ou saque.

| Critério | Sistema de Rifa em C | Rifa Tech | Rifa.Link | Rifa-me |
| --- | --- | --- | --- | --- |
| Operação offline (sem internet) | Sim (console local Windows) | Não (somente web) | Não (somente mobile) | Não (somente Android) |
| Taxa por bilhete / transação | Nenhuma | 6,8% + tarifa fixa (R$ 0,69 a R$ 3,99) | 10% boleto / 12% cartão + tarifas fixas | 6,8% + tarifa fixa (R$ 0,69 a R$ 3,99 ou 6%) |
| Taxa de saque / transferência | Nenhuma | R$ 10,60 | R$ 5,00 | Conforme tabela |
| Persistência e pagamento online | Não (RAM e dinheiro) | Sim | Sim | Sim |

## Funcionalidades

- **Seleção de perfil:** tela inicial com navegação por setas para alternar entre **Administrador** e **Usuário**.
- **Gestão do administrador:** cadastro sequencial de até cinco prêmios (`pre1` a `pre5`) e sorteio aleatório sem repetição restrito aos números comprados.
- **Cadastro e login de compradores:** registro de e-mail, nome e senha em `pessoas[108]` com autenticação via `autenticarPessoa()`.
- **Cartela interativa de 108 números:** grade `6 x 18` exibida com três dígitos (`001` a `108`), navegação por setas e ações individuais de reserva (`1`) ou compra (`2`).
- **Exibição do resultado:** apresentação dos cinco números sorteados com o respectivo prêmio (quando cadastrado) e o nome do vencedor.

## Requisitos

| Componente | Requisito | Observações |
| --- | --- | --- |
| Sistema operacional | Windows | Depende da API de console Win32 (`windows.h`) e de `conio.h`. |
| Compilador (opcional) | GCC / MinGW-w64 ou Dev-C++ | Necessário apenas para compilar a partir de `src/rifa.c`. |
| Codificação do fonte | Windows-1252 (ANSI) | Mantida para compatibilidade com `setlocale(LC_ALL, "portuguese")` no console. |

## Execução e compilação

### Executável pronto

O binário compilado (`30,5 KiB`) está disponível em `bin/rifa.exe` e na página de [Releases](https://github.com/Guilherme-Weber/sistema-de-rifa-c/releases/latest):

```powershell
.\bin\rifa.exe
```

### Compilação a partir do código-fonte

```powershell
gcc -std=gnu89 -O2 src/rifa.c -o rifa.exe
.\rifa.exe
```

A flag `-std=gnu89` é obrigatória em versões atuais do GCC porque o código usa convenções aceitas pelo Dev-C++ em 2020 (como `main()` sem tipo explícito de retorno e chamadas a `gets()`). O compilador emite avisos de segurança para `gets()`, mas conclui a geração do binário com código de saída `0`.

## Uso e controles

| Tela | Controle | Ação |
| --- | --- | --- |
| Menus (`TelaInicio`, `TelaADM1`, `TelaLoginCadastro`) | `↑` / `↓` e `Enter` | Move o marcador `@` entre as opções e confirma a seleção |
| Cartela (`telacomosnumeros`) | `↑` `↓` `←` `→` | Desloca o cursor pelos 108 números (passo de 4 colunas na horizontal) |
| Cartela (`telacomosnumeros`) | `1` / `2` / `0` | `1` reserva o número, `2` compra o número, `0` aplica as marcações na matriz global e retorna ao menu |

**Fluxo típico de teste:**

1. Escolha **Usuário** -> **Cadastro**, informe e-mail, nome e senha, depois faça **Login**.
2. Navegue pela cartela com as setas e compre pelo menos **cinco números** com a tecla `2`; tecle `0` para gravar as escolhas na cartela global (`matrizstats`) e voltar ao menu inicial.
3. Escolha **Administrador** -> **Cadastrar Prêmios** para registrar os cinco prêmios e, em seguida, **Sortear Vencedores**.

> [!IMPORTANT]
> O sorteio executa um laço até encontrar cinco números distintos com estado comprado (`matrizstats == 2`). Acione **Sortear Vencedores** apenas depois de comprar ao menos cinco números distintos; detalhes técnicos estão em [docs/arquitetura.md](docs/arquitetura.md#pontos-de-atenção-da-implementação).

## Documentação

| Documento | Conteúdo |
| --- | --- |
| [docs/arquitetura.md](docs/arquitetura.md) | Fluxo de telas, estruturas de dados em memória, controle de cursor Win32 e limitações conhecidas do código |
| [docs/requisitos.md](docs/requisitos.md) | Síntese estruturada da análise de concorrência, requisitos funcionais, não funcionais, regras de negócio e rastreabilidade |
| [docs/documentacao-projeto-integrador.docx](docs/documentacao-projeto-integrador.docx) | Documento acadêmico original completo (PM Canvas, análise de concorrência, casos de uso e protótipos de tela) |

As funções, structs e variáveis globais de [src/rifa.c](src/rifa.c) também possuem comentários no padrão [Doxygen](https://www.doxygen.nl/).

## Estrutura do repositório

```text
sistema-de-rifa-c/
├── bin/
│   └── rifa.exe                               Executável compilado para Windows (30,5 KiB)
├── docs/
│   ├── images/                                Capturas em 2x DPI das telas do console
│   ├── arquitetura.md                         Arquitetura em memória e análise técnica do código
│   ├── documentacao-projeto-integrador.docx   Documentação acadêmica original (UNIFACEAR, 2020)
│   └── requisitos.md                          Requisitos, regras de negócio e rastreabilidade
├── src/
│   └── rifa.c                                 Código-fonte completo (1.461 linhas, Windows-1252)
└── README.md
```

## Créditos acadêmicos

- **Autores:** Guilherme da Luz Weber (Sistemas de Informação) e Érick Alan da Silva (Análise e Desenvolvimento de Sistemas)
- **Orientador:** Prof. Rodrigo Bevilacqua Marcondes
- **Instituição:** Centro Universitário UNIFACEAR — Projeto Integrador I (2020)
