## :jigsaw: Engenharia de Software (Resumo)

### :wrench: Requisitos Funcionais

- Exibir produtos vendidos pelo estabelecimento.
- Detectar pagamento feito na máquina ao lado do totem.
- Gerar código do pedido.
- Enviar pedido para a interface dos funcionários (bar/cozinha).
- Controlar quantidade de itens no carrinho e na página de detalhes.

### :toolbox: Requisitos Não Funcionais

- Sistema seguro.
- Rápido.
- Disponível durante todo o horário de funcionamento.
- Interface limpa, intuitiva e alinhada com a identidade visual do bar.

### :clipboard: Regras de Negócio

- Inatividade > 5 minutos → voltar à tela inicial.
- Pagamento:
    - Pix → exibir QR Code.
    - Cartão → permitir NFC ou inserção.
- Só pode ir ao pagamento quem selecionou pelo menos 1 produto.

### :page_facing_up: Casos de Uso

| **UC01 – Selecionar Produto**  
| :---
**Ator**: Cliente  
**Descrição**: O cliente navega pelas categorias e seleciona um produto do catálogo do totem.  
**Fluxo Principal**:  
O cliente acessa a página inicial.  
O sistema exibe as categorias de produtos.   
O sistema exibe a lista de produtos disponíveis.  
O cliente toca em um produto para ver os detalhes.  
**Fluxos Alternativos**:  
**1A.** Catálogo indisponível → sistema exibe mensagem de erro.  
**Regras**:  
Exibir apenas produtos que estejam com estoque disponível.  

---

| **UC02 – Ajustar Quantidade do Produto**  
| :---
**Ator**: Cliente  
**Descrição**: O cliente aumenta ou diminui a quantidade de um produto antes de adicionar ao carrinho.  
**Fluxo Principal**:  
O cliente acessa a página de detalhes do produto.  
O sistema exibe botões de “+” e “–”.  
O cliente ajusta a quantidade desejada.  
**Regras**:  
Quantidade mínima: **1**.  
Quantidade máxima depende das regras do estabelecimento (não definida).  

---

| **UC03 – Adicionar Produto ao Carrinho**  
| :---
**Ator**: Cliente  
**Fluxo Principal**:  
O cliente seleciona um produto.  
Ajusta a quantidade.  
Clica em “Adicionar ao Carrinho”.  
O sistema confirma a adição.  
**Fluxos Alternativos**:  
**3A.** Produto fora de estoque → sistema bloqueia e exibe aviso.  

---

| **UC04 – Visualizar Carrinho**  
| :---
**Ator**: Cliente  
**Fluxo Principal**:  
O cliente toca no ícone do carrinho.  
O sistema exibe os produtos adicionados, quantidades e valores.  
**Fluxos Alternativos**:  
**2A.** Carrinho vazio → exibir tela de estado “vazio”.  

---

| **UC05 – Ir para o Pagamento**  
| :---
**Ator**: Cliente  
**Fluxo Principal**:  
O cliente acessa o carrinho.  
O sistema verifica se há ao menos um produto.  
O cliente confirma e vai para a página de pagamento.  
**Regras**:  
O botão de pagamento só é habilitado se houver **mínimo 1 produto** no carrinho.  
**Fluxos Alternativos**:  
**2A.** Carrinho vazio → sistema impede o avanço.  

---

| **UC06 – Selecionar Método de Pagamento**  
| :---
**Ator**: Cliente  
**Fluxo Principal**:  
O sistema exibe métodos disponíveis: Pix, Débito, Crédito.  
O cliente toca no método desejado.  
O sistema envia instruções para a máquina de pagamento.  
**Regras**:  
Pix → exibir QR Code na máquina.  
Cartão → aceitar NFC ou inserção.  

---

| **UC07 – Confirmar Pagamento**  
| :---
**Ator**: Cliente  
**Fluxo Principal**:  
A máquina registra pagamento concluído.  
O sistema recebe o status.  
O totem exibe mensagem de confirmação.  
O pedido é gerado com código único. 
O pedido é enviado para o sistema interno dos funcionários.  
**Fluxos Alternativos**:  
**1A.** Pagamento recusado → sistema exibe aviso e retorna a página incial.  

---

| **UC08 – Impressão do Ticket**  
| :---
**Ator**: Sistema (ação automática)  
**Fluxo Principal**:  
Após pagamento aprovado, o sistema imprime o ticket e a nota fiscal.  
O cliente retira o ticket.  

---

| **UC09 – Timeout por Inatividade**  
| :---
**Ator**: Sistema  
**Descrição**: Se o cliente ficar inativo, o totem se reinicia para evitar travamentos e filas.  
**Fluxo Principal**:  
O sistema detecta inatividade por 5 minutos.  
O sistema volta automaticamente para a página inicial. 
