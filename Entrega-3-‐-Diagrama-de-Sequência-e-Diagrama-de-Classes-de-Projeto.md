# Entrega 3: Modelagem Dinâmica e de Projeto

Nesta etapa, o foco foi detalhar o comportamento dinâmico do sistema através de Diagramas de Sequência e evoluir o modelo estrutural para um **Diagrama de Classes de Projeto**, incluindo métodos, parâmetros e tipos de retorno.

---

## 1. Cenário: Realizar Cadastro e Efetivar Assinatura
Este fluxo descreve a entrada de um novo cliente no sistema, a validação de segurança via SMS e a escolha de um plano de assinatura.

### 1.1 Protótipo de Referência
*(⚠️ Inserir aqui o print das telas de Cadastro e Seleção de Plano do seu Figma)*

### 1.2 Diagrama de Sequência

> **Descrição:** O diagrama detalha a troca de mensagens entre o Ator (Cliente), as interfaces de cadastro e as classes de negócio `VerificacaoSMS`, `Assinante` e `Assinatura`.

---

## 2. Cenário: Seleção de Produtos (Cesta) e Checkout
Este fluxo descreve a rotina semanal do assinante ao navegar pelo catálogo, montar a sua cesta de hortifrúti e realizar o pagamento.

### 2.1 Protótipo de Referência
*(⚠️ Inserir aqui o print das telas de Catálogo e Carrinho/Pagamento do seu Figma)*

### 2.2 Diagrama de Sequência
<img width="100%" alt="Diagrama de Sequencia 2" src="https://github.com/user-attachments/assets/04090a3e-1b79-4161-ba81-cd35c3ee7a99" />

> **Descrição:** Este diagrama utiliza um fragmento de **Loop** para representar a adição múltipla de itens à cesta e demonstra a comunicação síncrona com o sistema externo da **Operadora de Cartão** para a autorização do pagamento.

---

## 3. Diagrama de Classes de Projeto
Evoluímos o diagrama da Entrega 2 para um nível de detalhe técnico pronto para a implementação.

### 3.1 O Diagrama Final
<img width="100%" alt="Diagrama de Classes de Projeto" src="https://github.com/user-attachments/assets/466b6d46-3d3b-45fb-9583-4902b03ae3d6" />


### 3.2 Evolução e Decisões de Projeto
* **Atribuição de Responsabilidades:** Todas as 16 classes agora possuem métodos (operações) definidos. As responsabilidades foram distribuídas para garantir que a lógica de negócio (ex: `validarLimite()`, `calcularTotalCesta()`) esteja próxima dos dados.
* **Visibilidade e Tipagem:** Foi definida a visibilidade pública (`+`) para os métodos de interface e tipos de retorno específicos (`Boolean`, `Double`, `void`, `List`) para orientar o desenvolvimento.
* **Refinamento de Associações:** Revisamos as cardinalidades e as relações de Agregação (ex: Assinante dono do Cartão) e Composição (ex: Cesta pertence à Compra) para assegurar a integridade referencial do sistema.