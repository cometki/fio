# Fio — regras de trabalho para o Claude

O Fio ("da semana à vida") é um app de acompanhamento de mentoria e desenvolvimento pessoal, num único arquivo: `index.html`. Ele é publicado no GitHub Pages a partir da branch `main`.

**Todo comunicado, comentário, commit e PR é escrito em português.**

## Fluxo de desenvolvimento local

O desenvolvimento acontece na conversa com o Claude, na pasta local do Juliano. A automação pelo GitHub (Issues, workflows do Claude, mensagens entre agentes) **não** é usada.

**O Claude pode fazer sem pedir:** criar branches locais, executar verificações, editar arquivos e realizar testes.

**O Claude só faz depois da aprovação do Juliano:** commits locais.

**Só o Juliano faz:** push, publicação e merge. O Claude nunca executa essas operações.

1. **Antes de começar a editar,** confira a branch atual e se há alterações pendentes.
2. **Agrupe as melhorias na mesma branch de desenvolvimento.** Não crie uma branch nova para cada pequeno ajuste.
3. **Todas as alterações e todos os testes são feitos localmente.** Ao terminar um ajuste, informe em poucas linhas o que mudou, o que foi testado e as limitações, se houver.
4. **Somente quando o Juliano considerar a versão pronta,** entregue:
   - os comandos de envio ao GitHub, em bloco copy/paste compatível com o **PowerShell**, para ele executar;
   - o link direto para criar o Pull Request: `https://github.com/cometki/fio/compare/main...<branch>?expand=1`, ou o link do PR, se já existir;
   - o título do PR e um bloco Markdown pronto para colar, com resumo das alterações, correções realizadas, testes executados e limitações, se houver.
5. **Nunca inclua nos commits** dados pessoais, backups, credenciais ou informações financeiras.
6. **Comunicação objetiva,** sem burocracia nem etapas de aprovação desnecessárias durante o desenvolvimento local.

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
- **Versão:** o número aparece no título da aba e no menu (`index.html`), sempre igual nos dois.
  - **A cada ajuste local** entregue ao Juliano para testar, aumente o número final: `v2.041`, `v2.042`… (depois de `v2.049`, `v2.0410`).
  - **A cada versão publicada no GitHub,** o número principal avança: a publicação da série `v2.04x` sai como `v2.05`, e os ajustes seguintes são `v2.051`, `v2.052`…
- **Testes obrigatórios antes de entregar:**
  - abrir o app vazio e navegar por todas as telas (Semana, Mês, Ano, Vida, Mapa) sem erros no console;
  - testar no computador (1400 px) e no celular (420 px);
  - testar o fluxo do encontro (começar, pausar, retomar, concluir, cancelar) quando a mudança tocar nele;
  - importar um backup antigo e conferir que as contagens se mantêm.
