# Verde Vida - Loja Virtual de Plantas e Jardim

Projeto da disciplina de Programação Frontend I (CST em ADS - IFSC).
Site de uma loja virtual fictícia de plantas, vasos e produtos de
jardinagem. A Parte 1 foi construída apenas com HTML e CSS; na Parte 2 o
site ganhou JavaScript puro (módulos ES, sem bibliotecas), com os dados
guardados no `localStorage` do navegador.

## Autoria

Trabalho individual de:

- Fabliny Albuquerque Biano - 202610406237

## Descrição da loja

A Verde Vida é uma loja fictícia de plantas ornamentais, vasos, substratos,
adubos e ferramentas de jardinagem. O site simula uma interface completa de
e-commerce: vitrine de produtos, cadastro/login/perfil de cliente, loja com
filtros e carrinho de compras, e uma área administrativa com relatórios.
Na Parte 1, nenhum botão ou formulário executava ações de verdade. Agora os
formulários, o carrinho, a finalização da compra e os relatórios funcionam,
com os dados salvos no próprio navegador (não há servidor nem banco de dados).

## Funcionalidades

- **Catálogo** (index.html e loja.html) montado pelo JavaScript a partir de
  `data/produtos.js`, com busca, filtro por categoria e preço, ordenação,
  detalhes do produto em um `<dialog>` e controle de estoque.
- **Cadastro** com validação de nome, e-mail único, telefone, CPF (dígitos
  verificadores e CPF único) e senha forte, com indicador de força da senha.
- **Login** com mensagem genérica de erro, bloqueio de 60 segundos depois de
  3 tentativas erradas (a contagem continua mesmo recarregando a página) e
  "Lembrar de mim" (guarda só o e-mail, nunca a senha).
- **Sessão** que expira depois de 30 minutos sem uso, com aviso na página seguinte.
- **Menu dinâmico**: visitante vê "Entrar" e "Cadastrar"; cliente vê
  "Olá, nome", "Meu perfil" e "Sair"; o administrador vê também "Relatórios".
- **Perfil**: edição de nome, e-mail, telefone e senha (ID e CPF não podem
  ser alterados), exclusão da conta com confirmação e lista "Meus pedidos".
- **Carrinho** guardado por cliente (e um para o visitante, que é juntado ao
  do cliente no login), com cupom de desconto e cálculo de frete por CEP.
- **Finalização da compra** em 4 etapas (resumo, entrega, pagamento e
  confirmação), com pagamento simulado por Pix, cartão ou boleto.
- **Área administrativa** (relatorios.html): indicadores com gráfico de barras,
  relatório de clientes com busca, ordenação e paginação, bloqueio de
  clientes, relatório de compras com filtros combinados, alteração de status,
  impressão / PDF, exportação CSV e mensagens do formulário de contato.
- **Tema claro e escuro**, que segue o tema do sistema na primeira visita.

## Como executar

Os scripts são módulos ES (`<script type="module">`), que o navegador não
carrega quando o arquivo é aberto direto pelo `file://`. Por isso, é preciso
abrir o site por um servidor local:

- **VS Code:** instale a extensão Live Server, clique com o botão direito em
  `index.html` e escolha "Open with Live Server".
- **Python:** na pasta do projeto, rode `python -m http.server 8000` e abra
  `http://localhost:8000` no navegador.

Para começar do zero, apague os dados do site no navegador (DevTools > Application >
Local Storage) e recarregue a página.

## Dados para teste

### Conta de administrador

Criada automaticamente na primeira vez que o site é aberto:

- E-mail: `admin@verdevida.exemplo.com.br`
- Senha: `Admin2026`

### Cupons (data/cupons.js)

| Código | Regra | Compra mínima | Validade |
| --- | --- | --- | --- |
| `VERDE10` | 10% de desconto | R$ 50,00 | 31/12/2027 |
| `PLANTA15` | R$ 15,00 de desconto | R$ 100,00 | 30/06/2027 |
| `FRETEGRATIS` | frete grátis | R$ 80,00 | 31/12/2027 |
| `BEMVINDO20` | 20% de desconto | R$ 30,00 | vencido (31/01/2026), para testar a mensagem |

### Faixas de CEP para o frete

| CEP | Região | Frete |
| --- | --- | --- |
| 88000-000 a 89999-999 | Santa Catarina | R$ 12,90 |
| 80000-000 a 87999-999 | Paraná | R$ 18,90 |
| 90000-000 a 99999-999 | Rio Grande do Sul | R$ 19,90 |
| 01000-000 a 79999-999 | Demais regiões | R$ 29,90 |

Compras a partir de R$ 199,00 têm frete grátis.

### Cartão de crédito (pagamento simulado)

Qualquer número que passe no algoritmo de Luhn, por exemplo
`4111 1111 1111 1111`, com validade futura (ex.: `12/29`) e CVV de 3 números.
A loja guarda só os 4 últimos dígitos.

## Mapa do localStorage

Todos os valores são salvos dentro de um "pacote" `{ versao: 1, dados: ... }`.
Se um dado estiver ausente, corrompido ou com outra versão, o site usa o
valor padrão no lugar dele.

| Chave | Conteúdo |
| --- | --- |
| `loja:clientes` | lista de clientes e a conta de administrador (senha só como hash + salt) |
| `loja:compras` | compras registradas (CP001, CP002...) com itens, valores, entrega, pagamento e status |
| `loja:sessao` | usuário conectado e horário de expiração, aviso para a próxima página e e-mail lembrado |
| `loja:carrinho` | um carrinho por dono: `visitante` e o id de cada cliente |
| `loja:contadores` | últimos números usados nos IDs de clientes, compras e mensagens |
| `loja:mensagens` | mensagens do formulário de contato (lida ou não) |
| `loja:tema` | tema escolhido: `claro` ou `escuro` |
| `loja:estoque` | estoque atual dos produtos que já tiveram venda ou cancelamento |
| `loja:tentativas` | tentativas erradas de login e o fim do bloqueio |

## Estrutura de pastas

```
verde-vida/
├── index.html         Página inicial (destaque, sobre, produtos, contato)
├── cadastro.html       Formulário de cadastro de cliente
├── login.html          Formulário de login
├── perfil.html         Edição de dados do cliente + tabela "Meus pedidos"
├── loja.html            Catálogo com filtros + carrinho + finalização da compra
├── relatorios.html       Área administrativa (indicadores, clientes, compras, mensagens)
├── TESTES.md             Roteiro de testes manuais
├── css/
│   ├── base.css          Reset, variáveis de cor/fonte (temas claro e escuro), estilos globais
│   ├── layout.css         Estrutura: cabeçalho, menu, grids, rodapé
│   ├── componentes.css     Botões, cartões, formulários, tabelas, toasts, diálogo, indicadores
│   ├── responsivo.css      Media queries (desktop, tablet, smartphone)
│   └── relatorios.css      Estilo exclusivo da área administrativa + impressão
├── data/
│   ├── produtos.js        Os 12 produtos da loja
│   └── cupons.js          Cupons de desconto e faixas de CEP
├── js/
│   ├── storage.js         Único acesso ao localStorage (versão do esquema e valores padrão)
│   ├── utils.js           Validações, máscaras, formatação com Intl e normalização de texto
│   ├── clientes.js        Cadastro, perfil, bloqueio e mensagens de contato
│   ├── auth.js            Hash da senha, login, bloqueio, sessão e proteção das páginas
│   ├── produtos.js        Catálogo, filtros e estoque
│   ├── carrinho.js        Carrinho por cliente e junção do carrinho do visitante
│   ├── compras.js         Cupons, frete, registro das compras e status
│   ├── relatorios.js      Buscas, ordenação, paginação, indicadores e CSV
│   ├── ui.js              Toasts, diálogo, tema, menu e erros de formulário
│   └── pagina-*.js        Um arquivo principal para cada página
├── img/                  Imagens da loja (logo, banner, produtos, etc.)
├── scripts/              Script usado para gerar as imagens
└── validacao/              Prints das validações do W3C (feitos na Parte 1)
```

## Decisões técnicas

- **Módulos ES sem bibliotecas:** cada página carrega só o seu arquivo
  `pagina-*.js`, que importa o que precisa. Não há variáveis globais soltas.
- **Um único ponto de acesso ao localStorage** (`storage.js`), com
  `try/catch`, versão do esquema e valor padrão para dado ausente ou corrompido.
- **Senha:** o site guarda só o hash SHA-256 da senha junto com um salt
  aleatório de 16 bytes, gerados com a API `crypto.subtle` do navegador.
- **IDs sequenciais** (C001, CP001, M001) guardados em `loja:contadores`;
  o número nunca volta atrás, mesmo quando um registro é apagado.
- **Cópia dos dados na compra:** cada compra guarda o nome, o e-mail e os
  preços do momento da compra. Assim, o histórico continua certo mesmo se o
  cliente mudar os dados ou excluir a conta.
- **Estoque:** é conferido de novo na finalização; a baixa acontece depois da
  compra e o cancelamento devolve os itens uma única vez.
- **Segurança da interface:** textos digitados pelo usuário entram na página
  só com `textContent`, nunca com `innerHTML`.
- **Avisos sem alert/confirm:** o site usa toasts, mensagens junto aos campos
  com `aria-live` e `<dialog>` para confirmações.
- **Acessibilidade:** foco levado ao título de cada etapa da compra, foco
  devolvido ao botão que abriu o diálogo (Esc fecha), menu hambúrguer
  acessível pelo teclado, ordenação marcada com `aria-sort` e áreas de toque
  de pelo menos 44px.
- **Tema escuro:** as variáveis de cor do `:root` são redefinidas quando o
  `<html>` recebe `data-tema="escuro"`; na impressão vale sempre o tema claro.

