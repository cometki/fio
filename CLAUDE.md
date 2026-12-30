# Fio — regras de trabalho para o Claude

O Fio ("da semana à vida") é um app de acompanhamento de mentoria e desenvolvimento pessoal, num único arquivo: `index.html`. Ele é publicado no GitHub Pages a partir da branch `main`.

**Todo comunicado, comentário, commit e PR é escrito em português.**

## Fluxo de desenvolvimento local

O desenvolvimento acontece na conversa com o Claude. O Juliano executa o Git na máquina dele, no **PowerShell**. A automação pelo GitHub (Issues, workflows do Claude, mensagens entre agentes) **não** é usada.

1. **Comandos Git sempre em blocos copy/paste compatíveis com o PowerShell,** para o Juliano rodar manualmente.
2. **Antes de cada novo conjunto de alterações,** confira com ele a branch atual e se há alterações pendentes. Gere os comandos para criar uma branch nova a partir da versão-base correta, por exemplo `git status`, `git switch <base>`, `git pull`, `git switch -c <nova-branch>`.
3. **Todas as alterações e todos os testes são feitos localmente.** Várias correções podem ir na mesma branch até o Juliano ficar satisfeito.
4. **Ao terminar a tarefa,** gere um bloco copy/paste com os comandos de commit e push da branch, **sem executá-los**.
5. **Gere o link direto para criar o Pull Request:** `https://github.com/cometki/fio/compare/main...<branch>?expand=1`.
6. **Entregue o título do PR e um bloco Markdown pronto para colar,** com:
   - resumo das alterações;
   - correções realizadas;
   - testes executados;
   - limitações, se houver.
7. **Nunca faça push, merge nem publicação automaticamente.** Essas operações são do Juliano.
8. **Nunca inclua nos commits** dados pessoais, backups, credenciais ou informações financeiras.
9. **Comunicação objetiva,** sem burocracia nem etapas de aprovação desnecessárias durante o desenvolvimento local.

## Segurança e privacidade

- **O `index.html` publicado não pode conter dados de ninguém.** O objeto `SEED` precisa ficar vazio, e o app começa em branco. Os dados de cada pessoa vivem só no navegador dela (`localStorage`) e nos backups dela.
- Backups (`.json`) e arquivos pessoais **não** entram no repositório.
- **Nunca peça, mostre ou grave credenciais, tokens ou chaves.**
- **Não altere** workflows (`.github/workflows/`), permissões, segredos nem configurações de segurança ou do repositório sem autorização explícita do Juliano.

## Princípios técnicos

- **Preservar** a arquitetura, a identidade visual, as funcionalidades existentes, a metodologia aprovada e os **dados históricos**. Nada de reformulação geral.
- **Mudanças incrementais.** Ideias novas são discutidas, e mostradas em imagem quando forem visuais, antes de implementar.
- **Compatibilidade com backups antigos:** toda mudança no formato dos dados precisa de migração, e a importação de backups anteriores deve continuar funcionando.
- **Interface:**
  - linguagem simples, "menos é mais";
  - registros guardados ficam recolhidos e abrem com um clique;
  - datas em DD/MM/AA, com calendário.
- **Encontro:** é uma camada de acompanhamento sobre as páginas do Fio, e não as duplica. Tudo o que for salvo durante um encontro ativo fica ligado a ele pelo ID da sessão, e nunca pela data.
- **Versão:** aumente o número da versão (`vX.YY`) em cada entrega.
- **Testes obrigatórios antes de entregar:**
  - abrir o app vazio e navegar por todas as telas (Semana, Mês, Ano, Vida, Mapa) sem erros no console;
  - testar no computador (1400 px) e no celular (420 px);
  - testar o fluxo do encontro (começar, pausar, retomar, concluir, cancelar) quando a mudança tocar nele;
  - importar um backup antigo e conferir que as contagens se mantêm.
