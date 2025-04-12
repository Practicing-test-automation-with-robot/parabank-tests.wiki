# 🧱 Estrutura do Projeto de Automação (Robot Framework)

Aqui organizo o projeto de automação de uma forma **limpa, escalável e profissional**, separando bem os componentes para facilitar a manutenção e o crescimento do projeto 🧠🚀

---

## 📁 Exemplo de Estrutura de Pastas


---

## 🔍 Explicação das Pastas

- **`tests/`** → Onde ficam os arquivos `.robot` com os testes escritos.
- **`resources/`** → Contém os arquivos `keywords` com keywords reutilizáveis e 'variebles' com as váriáveis utilizadas nas keywords.
- **`libs/`** → Scripts Python auxiliares ou bibliotecas customizadas.
- **`results/`** → Local onde ficam os relatórios de execução e screenshots.
  - **`screenshots/`** → Imagens capturadas automaticamente via `Capture Page Screenshot`.
- **`run_tests.sh` / `run_tests.bat`** → Scripts para executar os testes sempre com a mesma estrutura de relatórios.
- **`requirements.txt`** → Lista de dependências para configurar o ambiente com `pip install -r requirements.txt`.
- **`README.md`** → Documentação básica de uso do projeto, instalação, como rodar, etc.

---
