# Projeto001 — Curso de Git

Este é um repositório "cobaia" desenvolvido puramente para fins de estudo, testes e experimentação prática de controle de versão durante o **Curso de Git**. O objetivo principal aqui é errar, corrigir e dominar o fluxo de trabalho do Git sem medo.

---

## 🚀 Propósito do Repositório

Diferente de um projeto de software final, o **Projeto001** funciona como um laboratório controlado. Ele serve para:
*   Consolidar comandos essenciais do Git (locais e remotos).
*   Praticar a resolução de conflitos de *merge*.
*   Simular fluxos de trabalho reais de engenharia de software e testes.
*   Testar configurações de ambiente (como chaves SSH e segurança de commits).

---

## 🛠️ Tecnologias e Ferramentas Praticadas

*   **Git:** Controle de versão distribuído.
*   **GitHub / GitLab:** Hospedagem de repositório remoto.
*   **Markdown:** Documentação e estruturação deste arquivo.

---

## 📖 Comandos Praticados até o Momento

Aqui está o "diário de bordo" dos comandos explorados neste laboratório:

### ⚙️ Configurações Iniciais
```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu-email@provedor.com"

🪵 Ciclo de Vida Local
git init — Inicializar o laboratório local.

git status — Verificar o estado dos arquivos (Untracked, Staged, Modified).

git add . — Preparar as alterações para o commit.

git commit -m "mensagem" — Gravar o instantâneo (snapshot) do código com mensagens claras.

🌐 Sincronização Remota
Bash
git remote add origin <url-do-repositorio>
git branch -M main
git push -u origin main
🧠 Boas Práticas Adotadas
Commits Atômicos: Realizar commits pequenos que resolvem apenas um problema por vez.

Mensagens Claras: Escrever mensagens de commit que expliquem brevemente o que foi feito e por que foi feito.

Ambiente Isolado: Uso do repositório para testes agressivos antes de aplicar os conceitos em projetos reais de desenvolvimento ou automação de testes.


