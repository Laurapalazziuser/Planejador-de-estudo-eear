# EEAR • BCT — Planejador de estudo

Aplicação web (PWA) voltada ao acompanhamento de estudos, planejamento diário, checklist verticalizado do edital e registro de simulados para **EEAR • BCT**.

## Funcionalidades

* **Home:** acompanhamento das metas por disciplina (Português, Inglês BCT, Matemática e Física) e acesso rápido ao cronômetro do próximo bloco de estudo.
* **Plano do dia & Edital:**
  * Visualização dos blocos por dia da semana (incluindo blocos configurados em 9h / `540` minutos) com marcação de conclusão.
  * Checklist verticalizado por disciplina para marcar tópicos dominados.
* **Simulados:** registro de conclusão (`Simulado Realizado`), campo de feedback/desempenho e notas por disciplina (`/24`).
* **Registros:** aba dedicada ao histórico completo dos simulados, exibindo **dia e mês**, pontuação total e por matéria, feedback salvo, ordenação **do mais novo para o mais antigo** e opção de excluir um registro específico.
* **Bloqueio por PIN:** tela inicial de acesso com validação local via `localStorage`.

## Persistência de dados

Os dados (blocos concluídos, edital, simulados, histórico de registros e estado de desbloqueio) são armazenados localmente no navegador por meio de `localStorage`.

## Estrutura dos arquivos

* `prototipo.html` — estrutura, estilos, lógica da aplicação e bloqueio por PIN.
* `manifest.json` — configurações de instalação como PWA.
* `service-worker.js` — suporte a cache e funcionamento offline.
* `icon.jpeg` — ícone da aplicação.

## Observações de uso e privacidade

* Evite armazenar informações sensíveis ou senhas pessoais no código-fonte ou no `localStorage`.
* Caso altere o PIN no código antes de publicar, lembre-se de que o código front-end fica visível em repositórios públicos; utilize um PIN combinado apenas para controle prático de acesso.
