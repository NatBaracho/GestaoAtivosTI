# 📌 Sistema de Gestão de Ativos de TI

Projeto desenvolvido em **C# com Windows Forms** para gerenciar equipamentos de TI (Notebooks e Servidores).  
A persistência dos dados é feita em um arquivo **JSON local**, dispensando banco de dados e tornando o sistema portátil e fácil de instalar.

---

## 🎯 Objetivo
Construir um sistema de gestão de equipamentos de TI totalmente funcional, aplicando conceitos de **Orientação a Objetos** e utilizando **serialização JSON** para persistência dos dados.

---

## 🚀 Funcionalidades
- Tela de **Login** com validação simples.
- Tela **Principal** com listagem dos equipamentos em `DataGridView`.
- Tela de **Cadastro** para inserir novos ativos.
- **Persistência em JSON**: leitura e gravação automática na mesma pasta do executável.
- Aplicação prática dos **4 pilares da POO**:
  - **Abstração**: classe base `Equipamento`.
  - **Encapsulamento**: propriedades com validações.
  - **Herança**: classes `Notebook` e `Servidor`.
  - **Polimorfismo**: cálculo de depreciação diferenciado por tipo de equipamento.

---

## 🛠️ Tecnologias Utilizadas
- **C# .NET (Windows Forms)**
- **System.Text.Json** para serialização
- **Orientação a Objetos (POO)**

---

## 📂 Estrutura do Projeto
- `Models/Equipamentos.cs` → Classe abstrata base.
- `Models/Notebook.cs` → Classe derivada para notebooks.
- `Models/Servidor.cs` → Classe derivada para servidores.
- `Models/AtivosRepository.cs` → Repositório que substitui o banco de dados.
- `FormLogin.cs` → Tela inicial de login.
- `FormPrincipal.cs` → Tela principal com listagem e ações.
- `FormCadastro.cs` → Tela de cadastro de novos ativos.

---

## ▶️ Como Executar
1. Clone este repositório:
   ```bash
   git clone https://github.com/NatBaracho/GestaoAtivosTI.git
   ```
2. Abra `GestaoAtivosTI.slnx` no Visual Studio.
3. Pressione `F5`.

> **Login de demonstração:** usuário `admin`, senha `1234`. Está fixo no código porque é um projeto de estudo; um sistema real precisa de usuários no banco e senhas com hash.

## 👤 Autor

**Natã Baracho** · [LinkedIn](https://www.linkedin.com/in/nat%C3%A3-baracho-7a997934a) · [GitHub](https://github.com/NatBaracho)
