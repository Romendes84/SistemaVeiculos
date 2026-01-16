# Sistema de Gestão de Veículos

## 📌 Descrição
Este projeto é um **Sistema de Gestão de Veículos** desenvolvido com a linguagem de progamação Java, orientado a objetos, com autenticação de usuários, controle de vendas, faturas, entregas ao domicílio, reclamações e simulação de pagamentos via MCX Express.  
O sistema foi projetado para estudo e portfólio, demonstrando boas práticas de POO, herança, polimorfismo, encapsulamento e abstração.

---

## 🛠 Tecnologias utilizadas
- Java 11+
- Orientação a Objetos (POO)
- Coleções Java (`List`, `Map`)
- Manipulação de datas e horários (`LocalDate`)
- IDE: VS Code, IntelliJ ou Eclipse
- Controle de versão: Git e GitHub

---

## 📁 Estrutura do projeto


/src
/domain
Veiculo.java (abstrata)
Carro.java
Moto.java
Caminhao.java
Cliente.java (abstrata)
ClienteNormal.java
ClienteEmpresa.java
Funcionario.java
Fatura.java
Reclamacao.java
/service
LojaVeiculos.java
AutenticacaoService.java
PagamentoMCXService.java
LogAuditoria.java
/main
Main.java
README.md



---

## 👥 Funcionalidades

### Área do Cliente
- Autenticação por nome de utilizador e palavra-passe
- Criação de conta se ainda não existir
- Comprar veículos (presencial ou não presencial)
- Simulação de pagamento MCX Express (geração de referência aleatória)
- Visualizar veículos disponíveis
- Consultar histórico de compras
- Solicitar entrega ao domicílio (com taxa adicional)
- Registrar reclamações com ID da fatura (somente dentro do prazo)

### Tipos de Clientes
- Cliente Normal
- Cliente Empresa / Associado
- Upgrade automático para Premium após 5 compras
- Funcionários sempre considerados Premium para compras pessoais

### Área do Funcionário
- Registrar compras presenciais
- Consultar histórico por cliente e histórico geral
- Visualizar faturamento total
- Ver clientes à espera de entrega
- Visualizar histórico de entregas
- Atender reclamações com base no ID da fatura

### Pagamentos
- Presencial: registrado pelo funcionário
- Não presencial: geração automática de referência MCX Express única

### Faturas
- ID único da fatura
- Dados do cliente
- Veículo adquirido
- Valor pago e descontos aplicados
- Tipo de entrega
- Data da compra
- Nome do funcionário (se presencial)
- Prazo máximo para reclamação

### Reclamações
- Apenas dentro do prazo permitido
- Validação automática pelo sistema
- Funcionário pode atender e atualizar status

---

## 🧠 Conceitos de POO aplicados
- Classes e objetos
- Herança e abstração (`Cliente` e `Veiculo`)
- Polimorfismo (descontos progressivos, métodos de exibição)
- Encapsulamento de dados sensíveis

---

## 📊 Diagrama UML (Classes e Relacionamentos)
**Classes:**
- `Veiculo` (abstrata) → `Carro`, `Moto`, `Caminhao`  
- `Cliente` (abstrata) → `ClienteNormal`, `ClienteEmpresa`  
- `Funcionario`, `Fatura`, `Reclamacao`, `LojaVeiculos`

**Relacionamentos:**
- Cliente → Fatura (1:N): cada cliente pode ter várias faturas  
- Funcionario → Fatura (0:N): cada funcionário pode registrar várias faturas  
- Fatura → Veiculo (1:1, composição)  
- Fatura → Reclamacao (0:N)  
- LojaVeiculos → Cliente, Veiculo, Fatura, Reclamacao (agregação)  
- Herança: ClienteNormal e ClienteEmpresa herdam Cliente; Carro, Moto, Caminhao herdam Veiculo

> Observação: Para o diagrama visual, use ferramentas como **draw.io** ou **Lucidchart** e adicione a imagem aqui no README.

---

## ⚡ Como executar
1. Abra a pasta do projeto na IDE Java (VS Code, IntelliJ ou Eclipse)  
2. Compile os arquivos Java:
```bash
javac -d bin src/domain/*.java src/service/*.java src/main/*.java
