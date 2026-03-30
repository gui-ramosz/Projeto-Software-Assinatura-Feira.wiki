# Entrega 2: Modelagem Estrutural e Diagrama de Classes

**Link do Vídeo Explicativo da Parte 2:** *https://drive.google.com/file/d/1sQfG9rksPz_h9eT7xQyjvjn-mMfgeDD8/view?usp=sharing*

**Link do Diagrama de Classes para consulta:** *https://drive.google.com/file/d/1DRvDEucb6zTC-FRFn_dOqyjwjfKgW9-a/view?usp=sharing*


## 1. Visão Geral da Arquitetura
Para o desenvolvimento do sistema, optamos por dividir a modelagem do domínio em dois módulos principais. Essa divisão garante um baixo acoplamento e facilitaria a manutenção de um código:
* **Módulo 1: Cadastro e Catálogo** - Responsável por gerir os clientes, segurança (SMS), planos disponíveis e a vitrine de produtos da semana.
* **Módulo 2: Logística e Checkout** - Responsável pela montagem do pedido semanal (cesta), definição de rotas/horários de entrega e integração com o sistema de pagamento.


## 2. Diagrama de Classes (UML)
<img width="900" alt="Diagrama de Classes UML" src="https://github.com/user-attachments/assets/b2979f4a-c73e-45b2-8803-597583371a81" />


---

## 3. Dicionário de Classes

### Módulo 1: Cadastro e Catálogo
* **Assinante:** Entidade central que armazena os dados do cliente e seu histórico.
* **VerificacaoSMS:** Classe de segurança para validar o número de celular do assinante via código com tempo de expiração.
* **Assinatura:** Representa o contrato ativo do cliente com o sistema, vinculando-o a um plano específico.
* **PlanoDeAssinatura:** Define os pacotes oferecidos (ex: Básico, Plus, Premium) e seus valores mensais.
* **RegraDePlano:** Composição do Plano, estabelece os limites de itens que podem ser escolhidos por categoria.
* **CatalogoDeProdutos:** A vitrine dinâmica atualizada semanalmente com a oferta de produtos.
* **Produto:** O item físico disponível para escolha.
* **CategoriaProduto:** Classifica os produtos (Fruta, Legume, Verdura) para aplicação das regras do plano.

### Módulo 2: Logística e Checkout
* **Compra (Pedido Semanal):** A transação gerada toda semana com base na assinatura ativa do cliente.
* **CestaDaSemana:** O recipiente virtual exclusivo de uma Compra, que agrupa os itens escolhidos.
* **ItemCesta:** Classe associativa que vincula um Produto à Cesta, registrando a quantidade exata desejada pelo cliente.
* **EnderecoDeEntrega:** Dados de localização espacial para o envio da feira.
* **PreferenciaDeEntrega:** Complemento do endereço, define janelas de horário e dias preferenciais do assinante.
* **Pagamento:** Registro financeiro gerado para aprovar a Compra semanal.
* **CartaoDeCredito:** Meio de pagamento vinculado ao Assinante.
* **OperadoraDeCartao:** Interface/Ator externo responsável por processar e autorizar a transação financeira.

---

## 4. Decisões de Projeto e Justificativas
1. **Evitamos Loops de Associação:** O `CatalogoDeProdutos` se liga apenas ao `Produto`. Não criamos uma ligação direta entre Catálogo e `CategoriaProduto` para evitar redundância, já que o catálogo descobre as categorias através dos próprios produtos que ele agrega.
2. **Separação de Endereço e Preferência:** Isolar a `PreferenciaDeEntrega` em uma classe própria permite que o sistema ofereça flexibilidade (ex: o cliente pode mudar o horário sem precisar recadastrar o endereço inteiro).


