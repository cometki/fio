# Fio — regras de trabalho para o Claude Code

O Fio ("da semana à vida") é um app de acompanhamento de mentoria e desenvolvimento pessoal, num único arquivo: `index.html`. Ele é publicado no GitHub Pages a partir da branch `main`.

**Todo comunicado, comentário, commit e PR é escrito em português.**

## Papéis

- **Juliano** (`cometki`): decisões estratégicas e **aprovação** de toda implementação, merge e deploy.
- **ChatGPT**: coordenação, metodologia e revisão. Escreve nas Issues pela conta do Juliano.
- **Claude Code**: implementação e testes.

## Dois modos de trabalho

- **Discussão** (automático): qualquer menção `@claude` da conta autorizada abre este modo. Nele, o Claude **só lê o código e comenta**. As ferramentas de edição ficam bloqueadas e o token do workflow é só de leitura, então não há como alterar arquivos, criar branches, fazer commits ou abrir PRs. É aqui que entram análises, planos e respostas a perguntas.
- **Implementação** (manual): só roda quando o **Juliano** inicia o workflow pela aba **Actions → Claude Code → Run workflow**, informando o número da Issue, **e** aprova a execução no ambiente protegido **`implementacao`**. Uma frase escrita numa Issue **não** autoriza implementação, porque a conta `cometki` também é usada pelo ChatGPT.

## Fluxo

1. **Uma Issue por etapa do projeto.** O corpo da Issue traz a decisão aprovada e o escopo. As discussões ficam nos comentários.
2. **Antes de implementar,** confira a decisão contra o código e responda, no modo discussão, com o plano: o que já existe, o que muda e como vai ser testado. **A implementação só acontece no modo implementação,** iniciado e aprovado pelo Juliano no GitHub.
3. **Implemente numa branch própria** (`etapa-N/descricao`) e abra um **PR** que referencie a Issue. O PR deve trazer o resumo das mudanças e o resultado dos testes.
4. **Nunca faça merge nem deploy.** Não envie nada para `main`. O merge é sempre do Juliano, depois da revisão.
5. **Dúvidas metodológicas** (o que medir, como nomear, regra de mentoria) não são decididas por você. Abra um comentário começando por **"Pergunta para o ChatGPT:"**, explique as opções e **pare** até haver resposta. O ChatGPT consulta o Juliano quando necessário.

## Comunicação entre agentes (evitar ciclos)

- **Nunca escreva `@claude` nos seus comentários,** nem mencione outros bots. Dirija-se ao ChatGPT pelo nome, sem `@`.
- Responda uma vez por pedido. Se não houver nada novo a acrescentar, não comente.
- Termine cada comentário com o estado: **"Aguardando aprovação de Juliano"**, **"Aguardando o ChatGPT"** ou **"Concluído"**.

## Segurança e privacidade

- **Não publique dados pessoais:** nomes, notas, anotações, backups ou datas de nascimento. O `index.html` publicado **não pode conter dados de ninguém**. O objeto `SEED` precisa ficar vazio, e o app começa em branco. Os dados de cada pessoa vivem só no navegador dela (`localStorage`) e nos backups dela.
- **Nunca peça, mostre ou grave credenciais, tokens ou chaves.**
- **Não altere** `.github/workflows/`, segredos ou configurações do repositório sem pedido explícito do Juliano.

## Princípios técnicos

- **Preservar** a arquitetura, a identidade visual, as funcionalidades existentes e os **dados históricos**. Nada de reformulação geral.
- **Mudanças incrementais,** uma etapa por vez.
- **Compatibilidade com backups antigos:** toda mudança no formato dos dados precisa de migração, e a importação de backups anteriores deve continuar funcionando.
- **Interface:** linguagem simples, "menos é mais", registros guardados ficam recolhidos e abrem com um clique, datas em DD/MM/AA.
- **Testes obrigatórios antes de abrir o PR:**
  - abrir o app vazio e navegar por todas as telas (Semana, Mês, Ano, Vida, Mapa) sem erros no console;
  - testar no computador (1400 px) e no celular (420 px);
  - testar o fluxo do encontro (começar, pausar, retomar, concluir, cancelar) quando a mudança tocar nele;
  - importar um backup antigo e conferir que as contagens se mantêm.
