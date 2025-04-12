# 🧱 Estrutura do Projeto

Aqui eu organizo o projeto de automação de uma forma limpa e escalável.

### 📁 Exemplo de Estrutura

automacao/ ├── tests/ │ ├── api/ │ └── web/ ├── features/ │ └── login.feature ├── steps/ │ └── step_definitions.py ├── fixtures/ ├── utils/ ├── data/ ├── reports/ └── README.md


### 🔍 Observações
- `tests/` → Onde ficam os testes organizados por tipo
- `features/` → Arquivos `.feature` para BDD
- `steps/` → Definições de passos do Cucumber/pytest-bdd
- `fixtures/` → Reutilização de dados e setup
- `utils/` → Funções auxiliares
- `data/` → Test data
- `reports/` → Relatórios de execução

Essa estrutura vai evoluindo conforme eu aprendo novas práticas 💪
