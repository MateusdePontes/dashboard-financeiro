# Painel financeiro

Dashboard web para acompanhar **receitas e despesas** em um só lugar, com gráficos, filtros combinados e cadastro de lançamentos. É um único arquivo HTML, sem instalação, sem build e sem servidor.

<<<<<<< HEAD
**Demo:** https://mateusdepontes.github.io/dashboard-financeiro/
=======
**Demo:** `https://SEU-USUARIO.github.io/dashboard-financeiro/` *(troque pelo seu endereço depois de ativar o GitHub Pages)*
>>>>>>> a80417b (Adiciona salvamento, CSV e edição)

## O que ele faz

- **Resumo:** total de receitas, total de despesas e saldo do período filtrado. O saldo fica vermelho quando é negativo.
- **Gráfico de barras:** receitas e despesas lado a lado, mês a mês.
- **Gráfico de rosca:** distribuição das despesas por categoria.
- **Filtros combinados:** período (mês), tipo (receita ou despesa), categoria e busca por texto na descrição. Todos funcionam juntos e atualizam resumo, gráficos e tabela ao mesmo tempo.
- **Lançamentos:** adicionar, **editar** e excluir registros.
- **Salvamento automático:** os dados ficam guardados no navegador (`localStorage`) e continuam ali ao recarregar a página.
- **CSV:** exportar os lançamentos para um arquivo e importar de volta (ou de uma planilha).
- **Tema claro e escuro:** acompanha a configuração do dispositivo.

## Tecnologias utilizadas

| Tecnologia | Uso |
|---|---|
| **HTML5** | Estrutura da página e formulário, com elementos semânticos |
| **CSS3** | Layout com Grid e Flexbox, variáveis CSS para as cores e `prefers-color-scheme` para o tema escuro |
| **JavaScript (puro, sem framework)** | Estado dos dados, filtros, cálculos, renderização da tabela e eventos |
| **[Chart.js](https://www.chartjs.org/) 4.4.1** | Gráficos de barras e de rosca |
| **Google Fonts** | Bricolage Grotesque (títulos e números) e Figtree (texto) |
| **API `Intl` / `toLocaleString`** | Formatação de valores em reais (R$) no padrão brasileiro |
| **`localStorage`, `Blob` e `FileReader`** | Salvar os dados no navegador e exportar/importar arquivos CSV |

Não há Node, npm, bundler nem dependências para instalar. Chart.js e as fontes são carregados por CDN.

## Decisões técnicas

### Chart.js 4.4.1

Biblioteca JavaScript gratuita e de código aberto que desenha gráficos em uma tag `<canvas>`. Sem ela, barras, eixos, legendas e tooltips teriam que ser desenhados à mão.

- Desenha o gráfico de barras (receitas e despesas por mês) e o de rosca (despesas por categoria).
- Mostra o valor formatado em reais ao passar o mouse sobre uma barra ou fatia.
- Lê as cores das variáveis CSS, então os gráficos acompanham o tema claro e escuro.
- A cada filtro ou novo lançamento, o gráfico antigo é destruído e um novo é criado com os dados filtrados.
- A versão é **fixada** (`4.4.1`) no endereço do CDN, para que uma atualização futura não quebre o painel sem aviso.
- É carregada com uma tag `<script>` apontando para o cdnjs, sem instalar nada.

### Google Fonts

Serviço gratuito do Google que entrega fontes para páginas web, para que o visual seja o mesmo em qualquer dispositivo, independentemente das fontes instaladas.

- **Bricolage Grotesque:** títulos e números grandes do resumo.
- **Figtree:** restante do texto (tabela, filtros e formulário).
- Há fontes reserva (`system-ui`, `sans-serif`): se o carregamento falhar, a página continua legível.
- Exige internet na primeira visita, e o navegador faz requisições aos servidores do Google. Para evitar isso, é possível baixar os arquivos das fontes e hospedá-los no próprio repositório.

### `Intl` (`toLocaleString`)

API de internacionalização que já vem no navegador, sem nada para baixar. Formata números e moedas conforme o idioma e o país. O `toLocaleString` usa esse recurso por baixo.

```js
const brl = v => v.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });

brl(1234.5) // "R$ 1.234,50"
```

- Uma única função formata os totais, os valores da tabela e os tooltips dos gráficos, com ponto nos milhares, vírgula nos centavos e o símbolo R$.
- As **datas não usam `Intl`**: o texto `2026-12-05` é apenas invertido para `05/12/2026`. Foi uma escolha deliberada, porque converter a data com objetos `Date` pode deslocar o dia por causa do fuso horário.

## Problemas que o projeto resolve

**Do ponto de vista de quem usa**

- **Dados financeiros espalhados e difíceis de ler.** O painel reúne receitas, despesas e saldo em uma tela, com gráficos que mostram a evolução e onde o dinheiro está indo.
- **Dificuldade de analisar só uma parte dos dados.** Os filtros combinados permitem, por exemplo, ver apenas as despesas de Alimentação em outubro, e tudo se recalcula na hora.
- **Controle feito à mão, sem visão geral.** O formulário atualiza resumo, gráficos e tabela imediatamente, sem recarregar a página.

**Do ponto de vista técnico**

- **Gráficos que não acompanhavam as mudanças.** A cada filtro ou novo lançamento, os gráficos são destruídos e recriados com os dados filtrados, evitando sobreposição e dados desatualizados.
- **Tema escuro com gráficos ilegíveis.** As cores dos gráficos são lidas das variáveis CSS, e eles são redesenhados quando o tema do dispositivo muda.
- **Tabela estourando a tela no celular.** A tabela rola na horizontal dentro do próprio cartão, sem criar rolagem lateral na página inteira.
- **Injeção de HTML pela descrição.** O texto digitado nos lançamentos passa por escape antes de ser exibido na tabela.
- **Acessibilidade básica.** Os gráficos têm descrição textual (`aria-label`), os botões de excluir informam qual lançamento removem e o foco do teclado é visível.
- **Valores no formato errado.** Todos os valores usam o padrão brasileiro (`R$ 1.234,56`) e datas em `dd/mm/aaaa`.
- **Dados perdidos ao recarregar.** Os lançamentos são gravados no `localStorage` a cada alteração e validados ao carregar, para que dados corrompidos não quebrem a página.
- **Dados presos na página.** A exportação e a importação em CSV (separador `;`, vírgula decimal, compatível com Excel em português) permitem fazer cópias e trazer dados de planilhas. Linhas inválidas são ignoradas e contadas na mensagem de status.
- **Erros de digitação.** É possível editar qualquer lançamento sem apagar e refazer.
- **Publicação simples.** Por ser um único arquivo estático, o projeto roda em qualquer hospedagem, incluindo o GitHub Pages, sem configuração extra.

## Formato do CSV

Primeira linha com o cabeçalho; separador `;` (ou `,`); data em `aaaa-mm-dd` ou `dd/mm/aaaa`; tipo `receita` ou `despesa`. Categorias desconhecidas viram "Outros".

```csv
data;descricao;categoria;tipo;valor
2026-12-05;Salário;Salário;receita;6200,00
2026-12-08;Aluguel;Moradia;despesa;1800,00
```

## Como rodar localmente

1. Baixe ou clone o repositório.
2. Abra o arquivo `index.html` no navegador.

É preciso conexão com a internet para carregar o Chart.js e as fontes.

## Como publicar no GitHub Pages

1. Envie o arquivo para o repositório com o nome `index.html`.
2. Vá em **Settings → Pages**.
3. Em **Branch**, escolha `main` e a pasta `/ (root)`, e clique em **Save**.
4. Aguarde alguns minutos e acesse o endereço indicado pelo GitHub.

## Limitações conhecidas

- Os lançamentos ficam salvos **no navegador**: cada navegador e dispositivo tem os seus dados, e eles somem se você limpar os dados do site. Exporte um CSV para ter uma cópia.
- Os dados iniciais são fictícios (jul a dez/2026), só para demonstração.
- Não há login, sincronização entre dispositivos nem importação de extratos bancários.
- Em repositório público, o código é visível a todos. Não coloque dados financeiros reais no arquivo.

## Próximos passos possíveis

- Metas e orçamento por categoria.
- Categorias personalizadas.
- Filtro por intervalo de datas.