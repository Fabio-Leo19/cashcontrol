# CashHawk 🦅💸  
_App de controle financeiro pessoal desenvolvido em Kotlin_

## 👋 Sobre o projeto

O **CashHawk** é o meu laboratório pessoal de Android: um app de controle financeiro que nasceu da vontade de organizar melhor minhas finanças **e**, ao mesmo tempo, praticar desenvolvimento mobile com **código limpo e arquitetura bem pensada**.

A ideia é simples:  
> Registrar receitas e despesas do dia a dia, visualizar o saldo de forma clara e ter uma base sólida para evoluir o app com novas features (API, login, gráficos, etc.).

Hoje o CashHawk funciona **100% offline** com armazenamento local usando **Room**, mas já está preparado para conversar com uma **API REST** que estou construindo em paralelo.

---

## 🎯 Objetivos do projeto

- Colocar em prática o que estudo de **Kotlin + Jetpack Compose**.
- Trabalhar com uma arquitetura **MVVM** organizada e fácil de manter.
- Pensar o app como algo que **poderia existir em produção**.
- Ter um projeto real para mostrar em **portfólio / entrevistas**.

---

## ✨ Funcionalidades atuais

- ✅ Cadastro de **receitas** e **despesas**
- ✅ Listagem de transações em ordem cronológica
- ✅ Cálculo de **saldo atual**
- ✅ Classificação por **categoria** (ex.: Alimentação, Moradia, Lazer, Outros)
- ✅ Armazenamento local com **Room**
- ✅ Arquitetura **MVVM**, separando bem UI, domínio e dados

### Em desenvolvimento / planejado

- 🔄 Integração completa com a **API REST** (Spring Boot)
- 🔐 Autenticação de usuário
- 📊 Dashboard com gráficos de gastos por categoria
- 📤 Exportar dados (CSV/Excel)
- 🧪 Mais testes automatizados

---

## 🛠️ Stack técnica

**Mobile**

- Kotlin
- Jetpack Compose
- ViewModel
- Coroutines + Flow
- Room (persistência local)
- Padrão MVVM
- Organização em camadas (presentation / domain / data)

> O foco é escrever código legível, testável e pronto para crescer sem virar um “bolo de if”.

---

## 🧱 Arquitetura em alto nível

O app é dividido em camadas para facilitar manutenção e testes:

- **presentation (ui / viewmodel)**  
  Telas em Compose + ViewModels expondo estado (StateFlow/LiveData).

- **domain**  
  Modelos de domínio e casos de uso (regras de negócio, como cálculo de saldo).

- **data**  
  Implementação dos repositórios e acesso a dados (Room e, futuramente, API).

Exemplo de organização de pacotes:

```text
app/
  ├─ data/
  │   ├─ local/          # Entidades Room, DAOs, Database
  │   ├─ repository/     # Implementações de repositório
  ├─ domain/
  │   ├─ model/          # Modelos de domínio (Transaction, Category, etc.)
  │   ├─ usecase/        # Casos de uso (ex.: CalculateBalanceUseCase)
  ├─ ui/
  │   ├─ home/           # Tela principal com lista e saldo
  │   ├─ transaction/    # Tela de criação/edição de transações
  │   ├─ components/     # Componentes reutilizáveis de UI
  │   └─ theme/          # Cores, tipografia, tema do app
  └─ core/
      └─ util/           # Helpers, extensions, mappers
