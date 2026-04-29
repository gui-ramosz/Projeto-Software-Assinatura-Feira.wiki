# Entrega 3: Modelagem Dinâmica e de Projeto

Nesta etapa, o foco foi detalhar o comportamento dinâmico do sistema através de Diagramas de Sequência e evoluir o modelo estrutural para um **Diagrama de Classes de Projeto**, incluindo métodos, parâmetros e tipos de retorno.

**Link do vídeo explicativo:** *https://drive.google.com/file/d/1cAIAOL0G9fxUO4fykdk5BweWLQyFhigg/view?usp=sharing*

---

## 1. Cenário: Realizar Cadastro e Efetivar Assinatura
Este fluxo descreve a entrada de um novo cliente no sistema, a validação de segurança via SMS e a escolha de um plano de assinatura.

### 1.1 Protótipo de Referência
<img src="https://github.com/user-attachments/assets/43a3bafc-7cd8-4217-8f4b-46152d9e4edc" width="800" alt="TelaValidação">
<img src="https://github.com/user-attachments/assets/2b4f6b22-6577-4c63-bb90-14a0bc80dff4" width="800" alt="TelaPlanos">

### 1.2 Diagrama de Sequência
<img width="100%" alt="Diagrama de Sequência 1" src="https://github.com/user-attachments/assets/e35d1e53-469a-4249-b388-43fc21bb7e5c" />

> **Descrição:** O diagrama detalha a troca de mensagens entre o Ator (Cliente), as interfaces de cadastro e as classes de negócio `VerificacaoSMS`, `Assinante` e `Assinatura`.

---

## 2. Cenário: Seleção de Produtos (Cesta) e Checkout
Este fluxo descreve a rotina semanal do assinante ao navegar pelo catálogo, montar a sua cesta de hortifrúti e realizar o pagamento.

### 2.1 Protótipo de Referência
<img src="https://github.com/user-attachments/assets/675df182-784b-47d7-82a2-eca9732122a9" width="800" alt="TelaFrutas">
<img src="https://github.com/user-attachments/assets/33aa82da-2660-4397-8c42-ba01e522d1bd" width="800" alt="TelaResumo Endereço">
<img src="https://github.com/user-attachments/assets/cbc014d1-2847-442f-890b-216b00cd0280" width="800" alt="TelaPagamento">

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